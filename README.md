<div align="center">

# 🚗 minha-frota

```
$ ./minha-frota --status
[■■■■■■■■■■] frota online · motoristas · pagamentos · manutenção · alertas
```

**Sistema web para quem aluga carros para motoristas de app.**
Tudo num lugar só: carro, motorista, quanto pagou, quanto deve e quando trocar a correia.

![status](https://img.shields.io/badge/status-em_produção-39FF14?style=flat-square&labelColor=0d1117)
![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore_·_Hosting_·_FCM-FFCA28?style=flat-square&logo=firebase&labelColor=0d1117)
![JS](https://img.shields.io/badge/Vanilla_JS-single--file-F7DF1E?style=flat-square&logo=javascript&labelColor=0d1117)
![mobile](https://img.shields.io/badge/mobile--first-PWA--like-c9d1d9?style=flat-square&labelColor=0d1117)

</div>

---

## `> contexto`

Meu pai aluga carros para motoristas. O controle era caderno + WhatsApp. Construí o **minha-frota** para ele controlar a frota pelo celular, de qualquer lugar, com os dados salvos na nuvem.

## `> features`

```diff
+ cadastro de carros com foto de capa, galeria ilimitada e vídeo (até 20 MB)
+ validação de placa no padrão antigo (ABC-1234) e Mercosul (ABC-1D23)
+ motorista vinculado ao carro, com atalho direto para o WhatsApp
+ aluguel semanal, mensal ou DIÁRIO — histórico de pagamentos e pendências
+ manutenções e quebras por carro (inclui correia dentada com lembrete periódico)
+ alertas de manutenção por notificação push (FCM) e e-mail
+ login com e-mail/senha e validação de domínio de e-mail
+ painel de admin: aprova, bloqueia e libera cadastros de novos usuários
+ layout travado para celular (sem zoom acidental, botões no tamanho certo)
```

## `> arquitetura`

```
 ┌────────────┐      ┌──────────────────────┐      ┌─────────────────────────┐
 │  celular   │◄────►│  Firebase Hosting    │      │  Google Apps Script     │
 │  / desktop │      │  index.html (SPA)    │      │  cron de avisos         │
 └─────┬──────┘      └──────────┬───────────┘      │  → e-mail + push (FCM)  │
       │  Auth (email/senha)    │                  └───────────┬─────────────┘
       ▼                        ▼                              │
 ┌────────────────────────────────────────────────────────────▼─┐
 │ Firestore (southamerica-east1)                               │
 │  users/{uid}/ cars · rentals · payments · maint · dispositivos│
 │  cadastros/{uid}  → pendente | aprovado | bloqueado           │
 │  fotos · videos · videoPartes  (mídia em chunks de 900 KB)    │
 └──────────────────────────────────────────────────────────────┘
```

## `> decisões de engenharia`

- **Zero custo de infraestrutura.** Sem plano pago do Firebase, então sem Cloud Storage. A mídia fica no próprio Firestore: as fotos ficam em uma coleção dedicada e são carregadas sob demanda, e o vídeo é quebrado em pedaços de 900 KB e remontado no cliente.
- **Segurança nas regras, não no front.** Quem é admin está definido apenas em `firestore.rules`, com e-mail verificado. O app só *descobre* se é admin ao tentar listar `cadastros`.
- **Avisos grátis.** Os lembretes de manutenção rodam num gatilho do Google Apps Script, em vez de Cloud Functions.
- **Deploy idempotente.** Um script PowerShell cria o projeto, o banco e as regras e publica o hosting em um comando.

## `> stack`

`HTML/CSS/JS (vanilla)` · `Firebase Auth` · `Cloud Firestore` · `Firebase Hosting` · `Firebase Cloud Messaging` · `Service Worker` · `Google Apps Script` · `PowerShell`

---

<sub>🔒 vitrine · o código-fonte é privado porque o sistema está em uso real com dados de clientes.</sub>
