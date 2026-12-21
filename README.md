# Client Portal — Design Engineering Case Study

**An anonymized case study of a B2B client portal for inventory, purchase
orders, and scheduled releases.**

![Client portal overview — interface recreation with fictional data](images/portal-overview-recreation.png)

A US print and signage company stores printed materials for its clients and
ships them in scheduled releases against purchase orders. For years that ran on
e-mail: clients asking what is in stock, what has shipped, what is left on
their PO, and when the next release can go out. I designed and built the portal
that replaced those threads.

**Author:** [João de Almeida](https://dealmeida.me) — Design Engineer
**Role:** Product design and frontend engineering, end to end, in collaboration
with the company's team.

> This case is anonymized at the client's request: no brand, client names,
> internal data, screenshots with real records, or source code are included.

## The problem

The domain is deceptively complex:

- Materials are stocked by carton, across multiple warehouses.
- Each client has purchase orders with validity windows and per-item balances:
  ordered, already released, scheduled, and remaining.
- A "release" is a scheduled shipment drawn against a PO, with line items,
  quantities, status, and delivery dates.
- Clients request releases; the company confirms, adjusts, or declines with a
  reason. Requests also arrive by e-mail and must land in the same queue.
- Clients must see their world clearly — and never the company's internal
  fields, other clients, or who internally handled a request.

## What was built

- **Client overview.** Stock, open POs, upcoming releases, and balances at a
  glance, per warehouse.
- **Orders and balances.** Every PO with per-item accounting: ordered,
  released, scheduled, and what is left — including after scheduled releases,
  so nobody double-spends a balance.
- **Release scheduling.** Clients build a release request item by item against
  a PO and warehouse, pick a date, and track it through scheduled → delivered,
  with notes and cancellation reasons when plans change.
- **A request inbox for the company.** Portal and e-mail requests land in one
  queue; the team confirms them into releases or declines with a reason the
  client can read.
- **Messaging in context.** Threads attached to a release, a PO, or the
  account — conversation lives next to the record it is about, not in an inbox.
- **Role-shaped data.** Client-facing views are separate database views that
  expose only what a client may read. Internal fields never reach the client
  API, by construction rather than by filtering in the UI.
- **Access flows.** Sign-in, welcome, and password reset designed as part of
  the product, for clients who log in a few times a month and forget how.

## Design

An operations tool used by non-technical clients and a busy internal team.
The design work was mostly information architecture: making balances, stock,
and release states legible at a glance; keeping the request flow to a few
confident steps; and giving the internal side density without clutter.
Status language is plain and consistent across both sides of the portal.

## Engineering

- **Frontend:** React and TypeScript, component-driven, with tested domain
  logic for dates, budgets, messages, and release requests.
- **Backend:** PocketBase as the data and auth layer, with schema migrations
  and purpose-built views per audience.
- **Deployment:** Azure Static Web Apps, as part of the company's web platform.
- **Quality:** unit tests around the money-and-quantity logic — balances,
  release math, and request state — where a silent bug becomes a wrong shipment.

## What this project demonstrates

Design engineering on unglamorous, high-trust software: modeling a real
operations domain, designing for two audiences with different permissions,
and implementing the interface and its logic with the care the domain demands.

## Elsewhere

- Portfolio: https://dealmeida.me
- LinkedIn: https://www.linkedin.com/in/jojoao/
- GitHub: https://github.com/xiskg
