# Research: sources/linux/net/mac80211/key.c

## Purpose

`key.c` implements mac80211 key lifetime, installation, removal, default-key selection, hardware crypto offload negotiation, software crypto state allocation, replay/MIC counters, WoWLAN GTK rekey support, and MLO link key switching.

## Important APIs/Data Structures

- `struct ieee80211_key` is allocated with variable-length key material and stores local/sdata/STA ownership, list membership, internal flags, cipher-specific RX/TX sequence state, crypto transforms, debugfs state, color, and public `struct ieee80211_key_conf`.
- Internal flags are `KEY_FLAG_UPLOADED_TO_HARDWARE` and `KEY_FLAG_TAINTED`.
- Key slots are separated into default data keys, management keys, and beacon keys using constants from `key.h`.
- Public lifecycle functions include `ieee80211_key_alloc()`, `ieee80211_key_link()`, `ieee80211_key_free()`, `ieee80211_free_keys()`, `ieee80211_free_sta_keys()`, `ieee80211_remove_link_keys()`, and `ieee80211_free_key_list()`.
- Default key APIs are `ieee80211_set_default_key()`, `ieee80211_set_default_mgmt_key()`, and `ieee80211_set_default_beacon_key()`.
- Driver-visible exported helpers include `ieee80211_iter_keys()`, `ieee80211_iter_keys_rcu()`, `ieee80211_get_key_rx_seq()`, `ieee80211_set_key_rx_seq()`, `ieee80211_gtk_rekey_add()`, `ieee80211_key_mic_failure()`, and `ieee80211_key_replay()`.

## Control Flow

Allocation in `ieee80211_key_alloc()` validates the key index, allocates enough memory for `struct ieee80211_key` plus material, initializes `conf`, sets cipher IV/ICV lengths, imports initial receive sequence counters, and prepares cipher-specific software transforms for CCMP, CMAC, GMAC, and GCMP.

Installation flows through `ieee80211_key_link()`. It locates the old key in STA PTK/GTK slots, per-link GTK slots, or interface default slots, rejects incompatible cipher switches, ignores identical reinstallations to avoid nonce/replay hazards, assigns owner pointers and a unique color, increments tailroom accounting, then calls `ieee80211_key_replace()`.

`ieee80211_key_replace()` handles the real transition. It resolves link and link-STA state, validates pairwise/WEP index rules, performs special pairwise rekey handling, disables old hardware offload when needed, attempts new hardware offload, links the new key into `sdata->key_list`, updates STA PTK/GTK pointers or interface/link GTK/default pointers with RCU assignment, refreshes fast RX/TX paths, and removes the old key from the list.

Hardware offload uses `ieee80211_key_enable_hw_accel()` and `ieee80211_key_disable_hw_accel()`. Offload is best effort for software-supported ciphers unless `SW_CRYPTO_CONTROL` makes fallback invalid. AP VLAN GTKs are not sent to drivers, inactive per-link keys are skipped, and tailroom counters are adjusted when keys move between software and hardware encryption.

Freeing replaces an active key with NULL, waits for network RCU users when needed, removes debugfs state, updates tailroom counters immediately or through `ieee80211_delayed_tailroom_dec()`, frees crypto transforms, and wipes memory with `kfree_sensitive()`.

## Dependencies

The file depends on crypto helpers (`aes_ccm`, `aes_cmac`, `aes_gmac`, `aes_gcm`, crypto utils), `driver-ops.h`, debugfs key support, station state, RCU, wiphy locking, and cfg80211 notifications. It also relies on `sta_info` aggregation helpers for pairwise rekey sequencing and on link data from MLO support.

## Integration Points

- Driver integration is through `drv_set_key()` and `drv_set_default_unicast_key()`.
- TX/RX fast paths consume RCU key pointers, `crypto_tx_tailroom_needed_cnt`, key colors, replay state, and STA encryption flags.
- Link switching calls `ieee80211_key_switch_links()` to disable keys for removed links and enable keys for added links.
- Interface teardown and link teardown collect keys with `ieee80211_free_keys()` or `ieee80211_remove_link_keys()` and free them after synchronization.
- cfg80211 is notified for GTK rekey events through `cfg80211_gtk_rekey_notify()`.

## Risks

- Key pointer updates are RCU-visible while key list mutation and ownership require the wiphy mutex; missing synchronization can expose freed key state to TX/RX.
- Tailroom accounting is intentionally conservative and includes AP VLAN propagation plus delayed decrements; incorrect deltas can trigger encryption tailroom warnings or waste memory.
- Pairwise rekey paths interact with aggregation and Extended Key ID. Incorrect ordering risks mixed-key A-MPDUs, plaintext leaks, or stalled aggregation.
- `KEY_FLAG_TAINTED` is used to drop/avoid reusing old keys across unsafe transitions; mishandling it can cause stale hardware keys or data leakage.
- Hardware offload return handling distinguishes unsupported, no space, driver-specific AP VLAN behavior, and fatal errors.

## Test/Build Signals

- Build coverage should include software crypto ciphers, MFP ciphers, `SW_CRYPTO_CONTROL`, AP VLAN, WoWLAN, and MLO link key switching.
- Runtime signals include warnings for invalid indexes, missing links, cipher mismatches, tailroom underflow, invalid sequence TIDs, failed hardware removal, and unsafe PTK replacement.
- Functional tests should cover key install/reinstall/free, PTK rekey with and without Extended Key ID, GTK/IGTK/BIGTK defaults, AP VLAN key inheritance, station roam delayed tailroom behavior, WoWLAN GTK rekey add, and active-link changes.
