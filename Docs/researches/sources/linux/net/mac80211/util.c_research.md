# Research: sources/linux/net/mac80211/util.c

## Purpose

`util.c` is the broad mac80211 utility layer. It provides exported helper APIs for driver-facing timing calculations, TX queue stop/wake management, interface and station iteration, workqueue submission, WMM defaults, management frame construction, hardware restart/reconfiguration, information element construction/parsing, channel definition derivation, DFS/P2P timing helpers, interface-combination checks, and capability emission for S1G/HE/EHT/UHR.

## Important APIs and Data Structures

- Driver-visible exports include `wiphy_to_ieee80211_hw()`, `ieee80211_generic_frame_duration()`, `ieee80211_rts_duration()`, `ieee80211_ctstoself_duration()`, queue stop/wake APIs, interface/station iterators, workqueue helpers, RSSI/timestamp helpers, radar notification, P2P NoA helpers, TXQ depth reporting, and NAN state reporting.
- Internal state is centered on `struct ieee80211_local`, `struct ieee80211_sub_if_data`, `struct ieee80211_link_data`, `struct ieee80211_chanctx`, `struct sta_info`, `struct ieee80211_txq`, and scan/capability descriptors such as `struct ieee80211_scan_ies`.
- Capability and operation builders manipulate HT, VHT, HE, EHT, UHR, S1G, WMM, AID, regulatory connection, and channel-switch elements in `sk_buff` payloads.

## Control Flow

TX queue flow tracks per-queue stop reasons under `queue_stop_reason_lock`, schedules pending SKBs, and wakes TXQs either immediately or through tasklets when driver stop reasons are cleared. Iteration helpers walk RCU-protected interface and station lists while honoring active-only and in-driver flags.

Suspend/restart flow stops queues and hardware, flushes scan/work state, restarts the driver, re-adds interfaces/channel contexts/stations/keys, restores BSS notifications and scheduled scans, then tears down or unblocks aggregation state. IE-building flow appends ordered per-band scan/probe capabilities and leaves descriptor offsets pointing into the final buffer. Channel helpers convert HT/VHT/HE/EHT/S1G operation information into validated `cfg80211_chan_def` values and downgrade invalid or unsupported widths.

## Dependencies

This file depends on public mac80211/cfg80211/netdevice/skbuff APIs plus internal `ieee80211_i.h`, `driver-ops.h`, `rate.h`, `mesh.h`, `wme.h`, `led.h`, and `wep.h`. It calls driver operation wrappers, cfg80211 regulatory/channel-combination helpers, rate control, mesh/P2P/scan helpers, LED helpers, key reenabling, WEP encryption for shared-key authentication, and KUnit visibility annotations.

## Integration Points

Drivers call the exported timing, queue, iterator, workqueue, radar, RSSI, timestamp, and TXQ-depth APIs. MLME, scan, AP, mesh, NAN, channel-context, regulatory, and restart paths use this file for shared behavior. Probe/auth/deauth/CSA helpers integrate with TX submission, while capability builders feed association/probe/beacon management frame construction elsewhere in mac80211.

## Risks

Queue stop reasons are refcounted and lock-sensitive; missed clears can deadlock TX, while premature wakes can reorder or transmit during flush/suspend. Reconfiguration is high blast radius because failure recovery rewrites in-driver flags, channel context presence, scheduled scans, and key state. IE ordering and length accounting must stay synchronized with scan buffer sizing. Channel width conversion has many interoperability workarounds, so small changes can break association on older APs or newer 6 GHz/EHT links. The listed source shows some duplicated code fragments, such as duplicate `AP_VLAN` handling and an unreachable `return 0`, which are useful build-risk signals for this snapshot.

## Test and Build Signals

Build signals include clean compilation with mac80211, cfg80211, PM, NAN, HE/EHT/UHR/S1G, DFS, and KUnit visibility configurations. Runtime signals include no WARNs from queue bounds, valid queue stop/wake traces, successful suspend/resume and hardware restart, correct scan/probe IE lengths, valid `cfg80211_chandef_valid()` results, correct radar/CAC events, stable P2P NoA timing, and driver callbacks receiving expected BSS/channel/queue notifications.
