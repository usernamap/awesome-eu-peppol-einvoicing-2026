# Awesome EU Peppol & E-Invoicing 2026 (Belgium 0208 · France 0225 · Germany ZUGFeRD · EN 16931) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated pan-European developer reference for **2026 mandatory B2B e-invoicing**, **OpenPeppol BIS Billing 3.0 (UBL 2.1)**, **ZUGFeRD 2.3 / Factur-X PDF/A-3 (CII)**, **EU VIES Art. 138 VAT verification**, and **ISO 20022 SEPA `pain.001` XML** credit transfers.

> **Pure Documentation & Open Reference Repository**: Zero local binary distributed; all integration snippets are pure HTTP/JSON/XML recipes.

---

## 1. European Mandatory B2B E-Invoicing Status (`2026–2027`)

| Country | Live Mandate / Milestone | Primary Standard & Peppol ICD Scheme | Live Developer Tools |
| :--- | :--- | :--- | :--- |
| **Belgium** | **Mandatory Jan 1, 2026** (All B2B VAT taxpayers) | **Peppol BIS Billing 3.0 (UBL 2.1)** · Schemes `0208:<KBO>` & `9925:be<KBO>` (`2.2M+` active participants) | [Belgium Peppol 2026 API](https://compliance.bltech.tech/be/peppol-2026-api) · [BE VAT & VIES](https://compliance.bltech.tech/vat/be) |
| **France** | **Sept 1, 2026** (Reception all / Emission GE-ETI) · **Sept 1, 2027** (SMEs/TPE) | **Factur-X PDF/A-3 (CII)**, UBL 2.1 & **PA/Peppol `0225:<SIREN>`** (`CIUS` + `CDV`) | [France 2026 API Guide](https://compliance.bltech.tech/fr/api-facturation-electronique-2026) · [PDF -> Factur-X](https://compliance.bltech.tech/fr/convertir-pdf-en-factur-x) |
| **Germany** | **Jan 1, 2025** (Reception) · **2027–2028** (Emission) | **ZUGFeRD 2.3 / Factur-X PDF/A-3** & **XRechnung** · Scheme `9930:<DE_VAT>` | [ZUGFeRD DE API](https://compliance.bltech.tech/de/zugferd-facturx-api) · [DE USt-IdNr.](https://compliance.bltech.tech/vat/de) |
| **Italy** | **Mandatory (Live)** | **FatturaPA (SDI)** & Peppol `0211` / `9906` | [IT Partita IVA Validator](https://compliance.bltech.tech/vat/it) |
| **Poland** | **Feb / Apr 2026** (KSeF phased rollout) | **KSeF FA(3)** & Peppol `9945` | [PL NIP Validator](https://compliance.bltech.tech/vat/pl) |
| **Netherlands** | Active B2G + B2B Peppol adoption | **SI-UBL 2.0 / Peppol BIS 3.0** · `0106:<KvK>` & `9944:<NL_VAT>` | [NL Btw Validator](https://compliance.bltech.tech/vat/nl) |
| **Spain** | Veri*Factu & Crea y Crece phased rollout | **Facturae / EN 16931** · `9920:<ES_NIF>` | [ES NIF/CIF Validator](https://compliance.bltech.tech/vat/es) |

---

## 2. Official OpenPeppol, CEN EN 16931 & EPC SEPA References

- **[OpenPeppol Directory API](https://directory.peppol.eu/)** — Official live participant lookup (`iso6523-actorid-upis`) and supported document types (`busdox-docid-qns`).
- **[Peppol BIS Billing 3.0 Specification](https://docs.peppol.eu/poacc/billing/3.0/)** — Pan-European UBL 2.1 / CII semantic rules & Schematron profiles.
- **[CEN EN 16931 Validation Artefacts](https://github.com/ConnectingEurope/eInvoicing-EN16931)** — Official European Commission CEF rules (`BR-16`, `BR-CO-10/13/15/16`).
- **[European Commission VIES REST API](https://ec.europa.eu/taxation_customs/vies/)** — Live intra-EU VAT verification & Directive 2006/112/EC Art. 138 `consultation_number`.
- **[EPC ISO 20022 SEPA Credit Transfer Rulebook](https://www.europeanpaymentscouncil.eu/)** — `pain.001.001.03` & `pain.001.001.09` XML schemas and Latin charset rules.

---

## 3. Open-Source Libraries & Hosted Zero-Dependency APIs

### Self-Hosted Open-Source Libraries
- **[ZUGFeRD/mustangproject](https://github.com/ZUGFeRD/mustangproject)** (Java) — ZUGFeRD / Factur-X writer & validator.
- **[phax/peppol-commons](https://github.com/phax/peppol-commons)** (Java) — OpenPeppol SML/SMP & AS4 reference stack.
- **[akretion/factur-x](https://github.com/akretion/factur-x)** (Python) — Factur-X PDF/A-3 XML extractor & embedder.
- **[horstoeko/zugferd](https://github.com/horstoeko/zugferd)** (PHP) — PHP ZUGFeRD / XRechnung / Factur-X library.
- **[gflohr/e-invoice-eu](https://github.com/gflohr/e-invoice-eu)** (TypeScript) — EN 16931 e-invoice generator.

### Hosted tools and API

**Try two invoices without a key.** [Open the sample CSV](https://compliance.bltech.tech/tools/csv-to-facturx#two-invoices), generate the batch and compare the two PDFs with the source rows. The ZIP includes a SHA-256 manifest. Use [the file guide](https://github.com/usernamap/eu-b2b-compliance-mcp/blob/v2.28.8/examples/csv-to-facturx.md) to check its contents.

BLTECH operates the API. [Compare the free limits, one-time pack and subscriptions](https://compliance.bltech.tech/pricing). The directory lookup below sends participant identifiers to OpenPeppol. Treat an unavailable registry as an inconclusive result.

- **[Bulk Supplier IBAN / BIC Validator & SEPA country checks](https://compliance.bltech.tech/tools/bulk-iban-validator)** — Review checksum failures and unexpected account countries. Verify account ownership independently.
- **[Full Nordics Peppol Suite: Norway EHF 3.0 (`0192`)](https://compliance.bltech.tech/no/ehf-3-0-validator-peppol) · [Sweden (`0007`)](https://compliance.bltech.tech/se/peppol-bis-3-faktura-validator) · [Denmark NemHandel (`0184`)](https://compliance.bltech.tech/dk/nemhandel-cvr-peppol-api) · [Finland OVT (`0037`)](https://compliance.bltech.tech/fi/finvoice-peppol-ovt-api)**.
- **[BLTECH compliance API](https://compliance.bltech.tech/)** — [REST requests](https://compliance.bltech.tech/docs/api), [27 MCP tools](https://compliance.bltech.tech/docs/mcp) and A2A. To authenticate a receipt, check both `server_authenticated: true` and `verification_status: "authenticated"` in the [verifier](https://compliance.bltech.tech/tools/verify-receipt). A checksum alone cannot identify the server.
  - **1-Call Pan-EU 2026 E-Invoicing Readiness Audit (Live INSEE + VIES Art. 138 + OpenPeppol Score `0–100` + Bulk CSV)**: [`POST /v1/readiness/einvoice-2026`](https://compliance.bltech.tech/tools/einvoice-readiness-2026) · [FR](https://compliance.bltech.tech/fr/test-eligibilite-facture-electronique-2026) · [BE](https://compliance.bltech.tech/be/peppol-readiness-check) · [DE](https://compliance.bltech.tech/de/e-rechnung-check-2026)
  - **Bidirectional E-Invoice Converter (Peppol UBL 2.1 / XRechnung 3.0 ↔ Factur-X CII ↔ Printable Hybrid PDF/A-3 + GiroCode EPC QR)**: [`POST /v1/convert/einvoice`](https://compliance.bltech.tech/tools/ubl-to-facturx) · [Français](https://compliance.bltech.tech/fr/convertir-ubl-factur-x) · [Deutsch](https://compliance.bltech.tech/de/xrechnung-zu-zugferd-pdf)
  - **Live OpenPeppol Participant & Capability Lookup (`0208`, `0225`, `9930`, EU-27) + Bulk CSV Peppol Readiness**: [`POST /v1/verify/peppol`](https://compliance.bltech.tech/tools/peppol-lookup) · [`POST /v1/validate/batch`](https://compliance.bltech.tech/tools/batch-validator)
  - **German KoSIT XRechnung 3.0 (`BR-DE-1..21`) & Leitweg-ID (`BT-10`) Validator / Generator**: [`/de/xrechnung-3-validator-api`](https://compliance.bltech.tech/de/xrechnung-3-validator-api)
  - **Belgian OGM/VCS (`+++XXX/XXXX/XXXXX+++` Mod-97), ISO 11649 `RF` & Swiss `QRR` Reference Engine**: [`POST /v1/validate/payment-ref`](https://compliance.bltech.tech/be/ogm-vcs-peppol-api) · [`/tools/eu-payment-references`](https://compliance.bltech.tech/tools/eu-payment-references)
  - **Create a hybrid PDF from structured data or attach matching XML to a supported PDF** — [`POST /v1/embed/facturx-pdf`](https://compliance.bltech.tech/tools/pdf-to-facturx) · [Stripe Guide](https://compliance.bltech.tech/guides/stripe-to-facturx)
  - **Generate EPC069-12 / GiroCode SEPA Payment QR Code (ISO/IEC 18004 ECC-M Vector SVG)**: [`POST /v1/generate/epc-qr`](https://compliance.bltech.tech/tools/epc-sepa-qr) · [GiroCode DE](https://compliance.bltech.tech/de/girocode-epc-qr-api)
  - **Generate Multi-VAT EN 16931 Factur-X CII & Peppol BIS 3.0 UBL 2.1 XML**: [`POST /v1/generate/facturx-xml`](https://compliance.bltech.tech/tools/facturx-generator)
  - **Generate & Pre-Flight Validate ISO 20022 SEPA Credit Transfer XML (`pain.001.001.03` / `.09`)**: [`POST /v1/generate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-pain001) · [`POST /v1/validate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-validator)
  - **1-Call EU Supplier KYB (INSEE + Live VIES Art. 138 + SEPA IBAN + Live Peppol)**: [`POST /v1/kyb/eu-supplier`](https://compliance.bltech.tech/tools/kyb-supplier)
  - **Integration examples and the 28-request Postman collection** — [`usernamap/eu-b2b-compliance-mcp`](https://github.com/usernamap/eu-b2b-compliance-mcp)
  - **Belgium Peppol 2026 Hub (`0208`/`9925` & OGM/VCS)**: [`usernamap/awesome-belgium-peppol-2026`](https://github.com/usernamap/awesome-belgium-peppol-2026)
  - **Germany & DACH E-Rechnung 2026 Hub**: [`usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026`](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026)
  - **French Factur-X 2026 Hub**: [`usernamap/awesome-france-facturx-2026`](https://github.com/usernamap/awesome-france-facturx-2026)

---

## 4. Test a lookup, a PDF and a transfer file

For the first two examples, inspect the JSON response before using any output. The Peppol lookup reports directory availability. For the invoice, check `valid` and `round_trip_verified` before decoding `pdf_base64`. A net amount of €290 at 19% VAT gives €345.10 gross.

```bash
# 1. Verify Belgian or French buyer on live OpenPeppol (0208 / 0225)
curl -q -fsS -X POST https://compliance.bltech.tech/v1/verify/peppol \
  -H "Content-Type: application/json" \
  -d '{"vat": "BE0403199702"}'

# 2. Generate a hybrid Factur-X / ZUGFeRD PDF/A-3 directly from JSON
curl -q -fsS -X POST https://compliance.bltech.tech/v1/embed/facturx-pdf \
  -H "Content-Type: application/json" \
  -d '{"invoice":{"invoice_number":"RE-2026-0042","issue_date":"2026-12-11","currency":"EUR","seller":{"name":"Muster SaaS GmbH","vat":"DE136695976","country":"DE"},"buyer":{"name":"Beispiel AG","vat":"DE811569869","country":"DE"},"lines":[{"description":"B2B API Plan","quantity":1,"unit_price":290,"vat_rate":19}]}}'
```

Use your own reviewed, synthetic `test-transfers.json` for the next request. The [request template](https://compliance.bltech.tech/docs/api) shows the required fields. Review the debtor, beneficiaries, execution date, amounts and currency and use numeric amounts. Never submit sample data to a bank.

```bash
curl -q -fsS -X POST https://compliance.bltech.tech/v1/generate/sepa-pain001 \
  -H "Content-Type: application/json" \
  --data-binary @test-transfers.json
```

## License
MIT

- **Universal E-Invoice Viewer & JSON Parser (EN / FR / DE / NL)**: [Factur-X / Peppol UBL / XRechnung 3.0 Viewer & `POST /v1/parse/einvoice`](https://compliance.bltech.tech/tools/einvoice-viewer) · [NL UBL Lezer](https://compliance.bltech.tech/nl/ubl-factuur-lezer) · [NL Peppol Check België](https://compliance.bltech.tech/nl/peppol-check-belgie)

- **ISO 20022 SEPA Direct Debit (`pain.008.001.02` & `.08`) + EPC016-08 Creditor ID Validator**: [SEPA pain.008 Generator & Pre-Flight Checker](https://compliance.bltech.tech/tools/sepa-pain008) — Check payment sequence, mandate reference, signature date and control sum.

- **ISO 20022 Bank Statement Reconciliation (`camt.053` & `camt.054` -> ERP JSON / CSV)**: [CAMT.053/054 Viewer & Parser](https://compliance.bltech.tech/tools/camt053-viewer) — Verify opening and closing balances separately for each currency. Check [service status](https://compliance.bltech.tech/status) independently.

- **Universal 5-Format Pan-EU E-Invoice Parser & Converter** (Factur-X CII, Peppol UBL, XRechnung 3.0, **Italy FatturaPA v1.2 SdI**, **Poland KSeF FA(3)** -> ERP JSON / Peppol UBL / Printable Hybrid PDF/A-3): [Italy FatturaPA Viewer](https://compliance.bltech.tech/it/lettore-fattura-elettronica-xml) · [Poland KSeF Viewer](https://compliance.bltech.tech/pl/podglad-faktury-ksef-xml).

## Batch CSV / Excel -> Pan-EU E-Invoices (`.zip`) & Nordics Coverage

- **[7-Format EU XML E-Invoice -> Human-Readable A4 Invoice & Hybrid PDF/A-3B Renderer](https://compliance.bltech.tech/tools/xml-to-pdf-invoice)** — Paste or drop any Peppol UBL, XRechnung 3.0, Factur-X CII, ebInterface 6.1, FatturaPA, KSeF FA(3), or Facturae XML to render a printable A4 invoice sheet and download a Hybrid PDF/A-3B with EPC069-12 SEPA QR.
- **Excel / CSV Invoice Register -> Hybrid Factur-X PDF/A-3, Peppol BIS 3.0, XRechnung 3.0, Dutch NLCIUS & Norway EHF 3.0 `.zip`** : [Batch CSV to Factur-X / Peppol `.zip` Generator](https://compliance.bltech.tech/tools/csv-to-facturx)
- **Excel / CSV -> ISO 20022 SEPA XML (`pain.001` & `pain.008`)** : [CSV to SEPA XML Converter](https://compliance.bltech.tech/tools/csv-to-sepa-xml)
- **Nordics Native Coverage**: [Norway EHF 3.0 (`0192` ELMA)](https://compliance.bltech.tech/no/ehf-3-0-validator-peppol) · [Sweden Peppol BIS 3.0 (`0007`)](https://compliance.bltech.tech/se/peppol-bis-3-faktura-validator) · Denmark NemHandel `0184` CVR · [Live Interactive 28-Endpoint API Runner](https://compliance.bltech.tech/docs/api)
