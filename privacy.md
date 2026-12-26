# Privacy Policy — Affiliate Companion for Shopify

**Effective Date:** December 26, 2026

Affiliate Companion for Shopify ("the Extension") is a client-side Chrome extension built to help independent affiliates and creators manage referral IDs, generate deep links and cart permalinks, and download public product media from Shopify storefronts.

## 1. Data We Collect & Store
- **No external servers or analytics:** The Extension does **not** run a backend server, collect telemetry, track browsing history, or transmit your data to us or any third party.
- **Local / Chrome-synced storage only:** Store origins, affiliate network selections, referral parameter keys/values, and optional coupon codes that you choose to save are stored exclusively in your browser's `chrome.storage.sync` storage (managed by your Google Chrome account).
- **No sensitive credentials:** The Extension never asks for or stores merchant passwords, payment information, or private API keys. It never reads cookie values or localStorage values—only key names on the active tab when you click the extension icon, strictly to detect which affiliate program a storefront uses.

## 2. How Permissions Are Used
- **`activeTab` & `scripting`:** Only when you click the extension icon, inspects the current tab to detect whether it is a Shopify storefront, identifies supported affiliate program signatures, and reads the public product `.js` JSON endpoint on product pages to load downloadable image URLs and variants.
- **`storage`:** Saves your store profiles in `chrome.storage.sync` so they persist across sessions and Chrome devices.
- **`clipboardWrite`:** Copies generated deep links, cart permalinks, coupon codes, and image URLs when you click a copy button.
- **`downloads`:** Downloads product images you select directly to your computer's `Downloads/affiliate-companion/` folder.

## 3. Third-Party Links
The Extension includes two optional links that open external Google Forms in a new tab only when you click them:
- **Request a network** (footer): `https://forms.gle/EFjDG9cLcx6dw7sc8`
- **Request Live Stats Access / add a brand** (Stats tab): `https://forms.gle/eRbX39vYqehRBGSP6`

Submissions to either form are completely optional and governed by Google's Privacy Policy.

## 4. Data Deletion
You can delete any individual store profile at any time from the **Vault** tab, or remove all stored data by uninstalling the Extension in `chrome://extensions`.

## 5. Contact
If you have questions about this privacy policy or want to request an affiliate network integration, please use the feedback form:
https://forms.gle/EFjDG9cLcx6dw7sc8
