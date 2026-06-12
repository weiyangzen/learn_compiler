# Research: sources/linux/net/mac80211/rx.c

## Purpose

`rx.c` is the central mac80211 receive path for 802.11 frames delivered by low-level drivers. It validates driver RX metadata, services monitor interfaces with radiotap frames, updates scanning state from beacons/probe responses, selects the receiving virtual interface/station/link, applies duplicate detection, A-MPDU reordering, power-save handling, decryption, defragmentation, A-MSDU conversion, mesh forwarding, data delivery, management/action queuing, and fast-RX shortcuts. It also exposes driver-facing RX entry points and helper APIs for station power-save and block-ack reorder maintenance.

## Important APIs and Data Structures

- Public/exported receive entry points: `ieee80211_rx_list()`, `ieee80211_rx_napi()`, and `ieee80211_rx_irqsafe()` accept frames from drivers in softirq/NAPI or IRQ-safe form.
- Driver-visible helpers: `ieee80211_sta_ps_transition()`, `ieee80211_sta_pspoll()`, `ieee80211_sta_uapsd_trigger()`, and `ieee80211_mark_rx_ba_filtered_frames()` let drivers report AP-link power-save and BA-filter state.
- Fragment-cache helpers: `ieee80211_init_frag_cache()` and `ieee80211_destroy_frag_cache()` initialize and purge `struct ieee80211_fragment_cache`.
- Receive context is carried in `struct ieee80211_rx_data`, including `local`, `sdata`, `sta`, `link`, `link_sta`, `skb`, `link_id`, `seqno_idx`, `security_idx`, selected key, and optional output list.
- RX metadata comes from `struct ieee80211_rx_status` in `IEEE80211_SKB_RXCB(skb)`, with fields such as band/frequency, encoding/rate, flags, link id, signal, chains, radiotap details, and hardware timestamp data.
- Reorder state uses `struct tid_ampdu_rx`, including the reorder ring, `head_seq_num`, timeout timer, filtered bitmap, and session timers.
- Fast-RX state uses `struct ieee80211_fast_rx`, installed per station by `ieee80211_check_fast_rx()` and cleared by `ieee80211_clear_fast_rx()`.
- The file relies heavily on mac80211 interface structures (`struct ieee80211_local`, `struct ieee80211_sub_if_data`, `struct sta_info`, `struct link_sta_info`, `struct ieee80211_link_data`) and Linux SKB queue/list primitives.

## Control Flow

The primary path starts in `ieee80211_rx_napi()` or `ieee80211_rx_list()`. `ieee80211_rx_napi()` wraps the call with RCU read locking and drains the resulting SKB list through GRO or `netif_receive_skb_list()`. `ieee80211_rx_list()` validates the local device state, RX band/rate metadata, link id range, and rate encoding constraints. It then optionally passes the frame through `ieee80211_rx_monitor()` to clone/copy it to monitor interfaces with radiotap metadata and clean the original SKB for normal processing.

Non-802.3 frames enter `__ieee80211_rx_handle_packet()`. This routine pulls/linearizes the MAC header, parses QoS into sequence/security indexes, notifies scanning code for beacons/probe responses, then either uses a supplied station, searches station tables by transmitter address, or fans out to matching virtual interfaces. Per interface/station, `ieee80211_rx_for_interface()` and `ieee80211_prepare_and_rx_handle()` select link/station context, attempt `ieee80211_invoke_fast_rx()` when possible, run address acceptance via `ieee80211_accept_frame()`, translate MLO link addresses when needed, and finally invoke the slow RX handlers.

The slow handler chain is split into an outer part and a locked inner part. `ieee80211_invoke_rx_handlers()` first performs duplicate and class/state checks, then calls `ieee80211_rx_reorder_ampdu()` to buffer or release A-MPDU frames. Released frames are then processed by `ieee80211_rx_handlers()` under `rx_path_lock`: more-data/PS-Poll/uAPSD handling, station statistics and power-save state, decryption, defragmentation, TKIP Michael MIC verification, A-MSDU split, data delivery, BAR/control processing, management validation, action-frame handling, userspace management delivery, action response generation, extension-frame queuing, and general management queuing.

The data path converts 802.11 data frames to 802.3 with `__ieee80211_data_to_8023()`, applies mesh forwarding via `ieee80211_rx_mesh_data()`, enforces port-control/encryption policy with `ieee80211_frame_allowed()`, handles TDLS channel-switch frames specially, updates dynamic power-save timers, and delivers through `ieee80211_deliver_skb()`. AP modes may bridge or internally forward frames back to the wireless medium.

The fast path is prepared by `ieee80211_check_fast_rx()`, which rejects unsuitable interface types, power-save configurations, unsupported ciphers, lack of authorization, or missing hardware reorder support. `ieee80211_invoke_fast_rx()` then requires duplicate validation, PN/decrypt validation for encrypted frames, expected DS bits/addressing, non-fragmented data, and simple SNAP payloads. If all checks pass it converts directly to 802.3 or handles A-MSDU/mesh, updates stats, and bypasses most slow handlers.

802.3 RX offload frames with `RX_FLAG_8023` use `__ieee80211_rx_handle_8023()`, requiring a station and installed fast-RX context before delivery through `ieee80211_rx_8023()`.

## Dependencies

- Kernel networking/SKB primitives: `sk_buff`, `skb_queue`, `netif_receive_skb`, `napi_gro_receive`, `dev_queue_xmit`, RCU, spinlocks, timers, tasklets, and statistics helpers.
- mac80211 internals from `ieee80211_i.h`, `driver-ops.h`, `led.h`, `mesh.h`, `wep.h`, `wpa.h`, `tkip.h`, `wme.h`, and `rate.h`.
- cfg80211 APIs for management delivery, spurious frame reports, control port delivery, BSS color collision reporting, OBSS beacon reporting, and station operation-mode notifications.
- Crypto helpers for WEP/TKIP/CCMP/GCMP/BIP decrypt/MIC verification.
- Mesh helpers for mesh path lookup, fast forwarding, MPP updates, RMC checks, path error generation, and mesh power-save flags.
- S1G support via `ieee80211_s1g_use_ndp_ba()` and S1G TWT action queuing.

## Integration Points

- Low-level drivers call the exported RX APIs and supply populated `ieee80211_rx_status` metadata in `skb->cb`.
- Monitor interfaces receive radiotap-decorated clones before the frame is cleaned for normal processing.
- Scan code is integrated by `ieee80211_scan_rx()` for beacons, probe responses, and S1G beacons observed on the RX path.
- Interface workers receive queued management/control/action SKBs through `ieee80211_queue_skb_to_iface()` for MLME, IBSS, mesh, TDLS, S1G TWT, channel-switch, and extension-frame processing.
- Driver callbacks are invoked for station notifications, BA events, TWT setup/teardown paths reached through S1G actions, decap offload toggles, and receive-side BA timeout events.
- cfg80211/userspace receives management frames through `cfg80211_rx_mgmt_ext()`, control-port traffic through `cfg80211_rx_control_port()`, and unprotected management indications through `cfg80211_rx_unprot_mlme_mgmt()`.
- The TX path is used for action responses, SA Query responses, DELBA messages, mesh forwarding, AP bridging, PS-Poll responses, and action return frames.

## Risks

- RX metadata correctness is critical: invalid rate encodings, stale link ids, missing timestamps, or inconsistent hardware decryption flags can cause drops or force the slow path.
- Security-sensitive logic spans key selection, MFP/BIP/BIGTK checks, replay/PN validation, fragment cache key-color checks, port-control bypass rules, and AP multicast data rejection.
- Reorder and defragment paths have concurrency and lifetime risk; they use timers, spinlocks, RCU station/link lookups, SKB ownership transfer, and delayed release into the same handler chain.
- Fast-RX is intentionally narrow. Enabling it for the wrong station/interface/cipher/power-save combination could bypass required validation, accounting, management side effects, or software reorder handling.
- MLO address translation and link selection depend on link-specific station/interface addresses and may fall back to frequency-derived link selection when drivers do not provide `link_id`.
- Monitor/radiotap handling mutates SKB layout and copies driver-provided radiotap fields; malformed driver flags or insufficient headroom can drop frames.
- Mesh forwarding and AP internal forwarding can consume, clone, or retransmit the original SKB, so ownership transitions must remain exact.

## Test and Build Signals

- This file contains `EXPORT_SYMBOL()` and `EXPORT_SYMBOL_IF_MAC80211_KUNIT()` hooks, indicating both driver API surface and KUnit-visible management-frame filtering.
- Build-time checks include many `BUILD_BUG_ON()` assertions for radiotap layout, PN field compatibility, and structure sizes.
- Runtime diagnostics include `WARN_ON()`, `WARN_ON_ONCE()`, `WARN_ONCE()`, debug counters, drop reasons via `kfree_skb_reason()`, and rate-limited logging.
- Meaningful tests should exercise monitor delivery, hardware and software decryption flags, MFP/BIP/BIGTK cases, A-MPDU reorder timeout/BAR release, fragment reassembly with protected frames, A-MSDU splitting, MLO link selection/address translation, AP/STA/mesh/NAN interface acceptance, fast-RX eligibility, 802.3 offload RX, and S1G TWT action queuing.
- A kernel build with mac80211, mesh, KUnit visibility, and representative driver configs is needed to cover conditional sections such as `CONFIG_MAC80211_MESH`, `CONFIG_MAC80211_VERBOSE_DEBUG`, and `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.
