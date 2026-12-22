# OpenLine Exchange

**Publish a receipt-backed offer with explicit usage rights and a checkable signature.** OpenLine Exchange uses static GitHub Actions + Pages to list OpenLine receipts with rights-in-file (OLH-1.0), including price and royalty terms. Purchase requests open an issue; transactions are off-platform.

## Quick start
1. Create this repo, paste files, commit.
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, Folder: **/docs** → Save.
3. Actions → **Add offer (OpenLine Exchange)** → paste a `receipt.latest.json` URL → set price + royalty → Run.
4. Visit: `https://<you>.github.io/<repo>/`

## Gates
- `policy.broker_ok` must be `true`
- `policy.use.sale` must be `true`
- Minimal schema: `claim`, `telem`, `policy` present

## Verification
If the receipt includes `sig.pub` (Ed25519 public key) and `sig.sig` (signature over the canonical JSON without `sig`/`offer`), the card shows **Verified** (signature verification of the receipt, not proof that its underlying claim is true or that a sale has settled). Otherwise: Unverified/No signature.

## What buyers see
Status (green/amber/red), Why, Policy (train/share/sale), Price, Royalty bps, Hash, and Signature badge.  
**Preview** opens the receipt; **Request Purchase** opens a prefilled GitHub Issue.

## Notes
- Money happens off-platform (invoice, Stripe, wire).
- Offers are just JSON files in `docs/offers/`. Forks can rebuild the index anytime.
