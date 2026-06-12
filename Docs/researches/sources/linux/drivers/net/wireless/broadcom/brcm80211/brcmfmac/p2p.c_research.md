# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.c

## Purpose

`p2p.c` implements cfg80211 peer-to-peer support for brcmfmac. It creates and destroys P2P virtual interfaces, configures firmware discovery, prepares P2P scans, handles remain-on-channel/listen operations, sends and receives P2P action frames, searches for peer channels, manages GO negotiation state, and synchronizes firmware interface events with cfg80211 wireless devices.

## Important APIs/Data Structures

- Public functions declared in `p2p.h` include attach/detach, add/delete vif, interface change, start/stop device, scan prep, remain-on-channel, listen complete, action-frame RX/TX complete, action-frame send, common-channel scan, P2P probe request notification, and interface-removed handling.
- Internal firmware request structures include `brcmf_p2p_disc_st_le`, `brcmf_p2p_scan_le`, P2P public/action/GAS frame views, and `brcmf_config_af_params`.
- State lives in `struct brcmf_p2p_info` from `p2p.h`, including BSS slots, status bitmask, listen cookie, action-frame completions, generated MAC addresses, and `afx_hdl`.
- Important constants define social channels, P2P wildcard SSID, dwell times, action-frame categories/subtypes, retry limits, disable timeout, and scan timing.

## Control Flow

Attach records the primary BSS vif in the P2P state and optionally creates a P2P device immediately. P2P device creation allocates a cfg80211 vif, derives device and interface MAC addresses, configures firmware P2P state, arms firmware-event waiting, enables discovery, waits for interface-add event, records the discovery vif, validates bsscfg index, and initializes action-frame work/completions.

Scan preparation detects P2P wildcard SSID requests, extracts the listen channel from request IEs, clears GO-negotiation state, enables firmware discovery, and overrides the escan callback. P2P escan then builds firmware scan parameters with state-specific SSID handling, dwell/probe timing, channel list conversion, and `"p2p_scan"` submission.

Remain-on-channel maps cfg80211 channel requests to firmware discover-listen state and tracks a cookie until firmware reports listen completion. Cancel operations abort ongoing listen state and clear status bits.

Action-frame TX classifies public P2P, P2P action, and GAS frames, tunes dwell time and MPC behavior, optionally searches the peer channel with the AFX worker, aborts scans if needed, sends `"actframe"` firmware requests, waits for completion, handles retries/dwell overflow, and optionally waits for expected follow-up frames. RX handlers classify incoming action frames, report them to cfg80211, resolve GO-negotiation collisions, cancel remaining dwell for expected responses, and update stored peer/listen-channel state.

Virtual-interface creation maps cfg80211 types to firmware `p2p_ifadd` requests, waits for firmware interface-add events, registers netdevices for client/GO interfaces, and stores the chosen BSS slot. Deletion disables or releases firmware P2P interfaces, waits for interface-delete events, removes kernel interfaces, and clears BSS slots.

## Dependencies

This file depends on Linux cfg80211, netdevice, Ethernet helpers, RTNL locking, completions, workqueues, jiffies, and SKBs. Internal dependencies include `core.h`, `debug.h`, `fwil.h`, `fwil_types.h`, `p2p.h`, `cfg80211.h`, and `feature.h`. It uses firmware iovar and command helpers, cfg80211 vif-event helpers, scan abort/complete helpers, channel conversion via `d11inf`, and feature checks such as RSDB.

## Integration Points

Cfg80211 operation handlers call the P2P add/delete/start/stop/scan/remain/action-frame functions. Firmware event handling calls notification functions for listen completion, action frame RX, action TX completion, management P2P probe requests, and interface removal. `fwil_types.h` provides the firmware request layouts. `cfg80211.c` supplies vif allocation, event arming/waiting, scan state, and management-frame reporting. Feature detection controls whether a second P2P connection slot is allowed.

## Risks

P2P is timing-sensitive. Incorrect dwell time, scan cancellation, MPC toggling, or action-frame retry behavior can cause discovery or GO negotiation failures. Firmware event waits can timeout and leave partially created vifs. Status bits and completions must be cleared in all paths to avoid stale listen/action-frame state. MAC address derivation must avoid collisions with the primary interface. Multi-P2P support depends on RSDB; using the second connection slot without support is rejected. Interface deletion races with firmware disable/delete events and cfg80211 unregister paths.

## Test/Build Signals

Build signals include successful cfg80211-enabled brcmfmac compilation and no missing firmware type definitions from `fwil_types.h`. Runtime signals include creating a P2P device, successful `p2p_find`, remain-on-channel callbacks, action-frame TX acknowledgements, GO negotiation, P2P client and GO vif creation/deletion, and clean detach. Stress tests should cover concurrent station connection plus P2P action frames, scan abort during action TX, GO negotiation collision, dynamic P2P device creation/removal, RSDB-disabled second connection attempts, and firmware event timeout paths.
