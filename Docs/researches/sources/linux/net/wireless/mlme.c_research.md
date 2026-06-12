# Research: sources/linux/net/wireless/mlme.c

## Purpose
Implements cfg80211 MLME service access point behavior: authentication/association/deauthentication/disassociation handling, management frame registration and TX/RX, MIC failure notification, DFS/CAC/radar event processing, background radar detection, and MLO association link updates.

## Important APIs/Data Structures
Major exported or internal APIs include `cfg80211_rx_assoc_resp()`, `cfg80211_rx_mlme_mgmt()`, `cfg80211_auth_timeout()`, `cfg80211_assoc_failure()`, `cfg80211_tx_mlme_mgmt()`, `cfg80211_michael_mic_failure()`, `cfg80211_mlme_auth()`, `cfg80211_mlme_assoc()`, `cfg80211_mlme_deauth()`, `cfg80211_mlme_disassoc()`, `cfg80211_mlme_register_mgmt()`, `cfg80211_mlme_mgmt_tx()`, `cfg80211_rx_mgmt_ext()`, `__cfg80211_radar_event()`, `cfg80211_cac_event()`, background radar helpers, `cfg80211_assoc_ml_reconf()`, and `cfg80211_mlo_reconf_add_done()`. `struct cfg80211_mgmt_registration` tracks userspace management frame subscriptions.

## Control Flow
Association responses are converted into connect response parameters, including MLO link data, then sent to nl80211 and SME state machines while consuming BSS references. Auth/deauth/disassoc frames are classified and routed to nl80211 notifications plus SME callbacks. Association requests validate MLO consistency, local address conflicts, and capability masks before `rdev_assoc()`, then hold referenced BSSes on success. Management registration validates frame type/subtype support and match uniqueness, updates driver registration masks, and dispatches received matching frames to userspace. Radar/CAC paths update DFS/CAC channel state, notify nl80211, and schedule regulatory propagation or background CAC completion/abort work.

## Dependencies
Depends on cfg80211 core state, nl80211 notification functions, SME helpers, BSS reference helpers, ieee80211 management frame parsers, driver operation wrappers, WEXT for optional MIC events, channel DFS helpers, and cfg80211 workqueues.

## Integration Points
Called by drivers reporting MLME events, by nl80211 command handlers initiating MLME operations, by core teardown paths, and by radar/regulatory workflows. It updates `wireless_dev` connection/link/CAC state used by `core.c`, `chan.c`, SME, and scan/BSS code.

## Risks
BSS reference ownership is subtle across association success, failure, SME retry suppression, and MLO reconfiguration. Management frame registration uses spinlocks and deferred work; duplicate match handling can update multicast state in place. Address validation for management TX must remain aligned with MLO and random-TA feature flags. DFS state transitions have timing assumptions and interact with concurrent operating channels and background radar ownership.

## Test/Build Signals
Builds into `cfg80211.o`. Tests should cover auth/assoc/deauth/disassoc notifications, association failure cleanup, MLO link validation and reconfiguration, management registration duplicates and socket cleanup, management TX address rules, MIC failure events with/without WEXT, radar detected, CAC started/finished/aborted, background CAC ownership, and DFS channel update timers.
