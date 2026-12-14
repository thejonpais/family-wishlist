# Family Wish List 🎁

Single-file static web app (GitHub Pages): each family member lists their favorite product in each category (flowers, cake, chocolate, LEGO, ...) with a store, link, notes, price range and priority. The Shop tab shows a person's exact pick and a Buy it button.

* **No server, no accounts, no API keys.** Hosted files contain no secrets.
* **Sync:** same keyless layer as Family Table. Every record (one per favorite / person / custom category) is end-to-end encrypted (AES-GCM, key derived from the secret in the family link `#f=<secret>`) and stored as a retained message on free public MQTT brokers over WSS (shiftr.io, HiveMQ, EMQX). Every phone keeps a full copy and merges last-write-wins per record, so edits to different favorites never clash.
* **Join:** open the family link (Family tab -> Share link). Anyone holding the link can read and edit.
* **Backup:** Family tab -> Export / Import JSON (does not include the family link).
* Limits: one record must stay under ~56 KB; relays are public free services with no uptime guarantee.
