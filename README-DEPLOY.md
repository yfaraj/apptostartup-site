# AppToStartup static website

## Routes
- `/` English company homepage
- `/fr/` French company homepage
- `/farajenda/en/` FARAJENDA English privacy policy draft
- `/farajenda/fr/` FARAJENDA French privacy policy draft

## Cloudflare Pages deployment
1. Extract this ZIP and upload the folder contents to a GitHub repository (keep `index.html` at repository root).
2. In Cloudflare, open Workers & Pages and create a Pages project connected to that repository.
3. For plain HTML, use build command `exit 0` and repository root as output directory, if prompted.
4. Deploy, then Pages project → Custom domains → add `apptostartup.ca`.
5. Follow Cloudflare's nameserver/DNS instructions. If GoDaddy currently manages DNS, do not replace nameservers until you have copied all existing DNS records. Preserve MX, SPF, DKIM and DMARC records so business email continues working.
6. Test all four routes on desktop and mobile.

Official instructions:
https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
https://developers.cloudflare.com/pages/configuration/custom-domains/

## MUST complete before publishing the FARAJENDA privacy pages
The privacy pages are drafts, not legal advice or App Store-ready legal documents. Replace bracketed items and verify every statement against the shipping app:
- Full legal operator name and official mailing address.
- Name/title and contact details of the privacy officer.
- Exact data collected/processed, including shared text, extracted appointment details, calendar data, support, logs and diagnostics.
- Whether anything is stored, where, for how long and how it is deleted.
- Audit all SDKs, analytics, crash reporting, AI/model dependencies, network requests and third-party providers.
- Verify App Store/StoreKit purchase and subscription flows.
- Verify on-device processing and EventKit statements against the release build. Never claim no data leaves the device without an audit.
- Confirm age rating, intended audience and child-related handling.
- Review for Québec Law 25 and other applicable laws.

The CAI states that organizations collecting personal information by technological means must publish a privacy policy, and publish the title and contact information of the person responsible:
https://www.cai.gouv.qc.ca/protection-renseignements-personnels/information-entreprises-privees/collecte-renseignements-personnels_entreprises/
https://www.cai.gouv.qc.ca/protection-renseignements-personnels/sujets-et-domaines-dinteret/principaux-changements-loi-25

## Implementation notes
- The website has no contact form, analytics or advertising scripts. Contact links open the visitor's email or phone app.
- Google Fonts is loaded remotely. For a zero-third-party-request site, self-host the fonts or remove the @import at the top of `assets/styles.css`.
- Review service and product claims before publishing so they match the services you can actually deliver and the released FARAJENDA feature set.
