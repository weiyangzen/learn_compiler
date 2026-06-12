# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_cgx.c

## Purpose

This file bridges RVU Admin Function resource management with CGX/RPM MAC ports. It maps CGX LMACs to RVU PFs, initializes CGX event handling, forwards link events to PF drivers over mailbox-up messages, and implements mailbox handlers for MAC RX/TX, statistics, FEC, MAC address filters, promiscuous mode, PTP RX timestamping, link events, internal loopback, pause/PFC, link mode, and MAC reset.

## Important APIs/Data Structures

- `struct cgx_evq_entry` stores queued CGX link events for workqueue processing.
- `rvu_cgx_init()`, `rvu_cgx_exit()`, and `cgx_start_linkup()` manage CGX discovery, PF mapping, X2P reset release, event registration, receive enablement, and link-up start.
- Mapping helpers include `rvu_cgx_pdata()`, `rvu_first_cgx_pdata()`, `cgxlmac_to_pf()`, and internal `cgxlmac_to_pfmap()`.
- Permission and feature helpers include `is_cgx_config_permitted()` and `is_mac_feature_supported()`.
- Mailbox handlers cover CGX/RPM stats, stats reset, FEC stats, MAC address set/add/delete/get/reset/update, max DMAC entries, promisc, PTP RX enable/disable, link event enable/disable, link info, features, internal loopback, pause frame config, PFC config, FEC parameters, auxiliary link info, and link mode.
- Runtime state is stored in `rvu->pf2cgxlmac_map`, `rvu->cgxlmac2pf_map`, `rvu->cgx_idmap`, `rvu->pf_notify_bmap`, `rvu->cgx_evq_head`, and per-PFVF `cgx_in_use`/`cgx_users`.

## Control Flow

- During RVU hardware setup, `rvu_cgx_init()` discovers maximum CGX port IDs, builds a CGX ID-to-device map, maps enabled LMACs to PFs starting at `PF_CGXMAP_BASE`, allocates NPC pkinds for mapped PFs, records each PF's NIX block based on P2X connectivity, clears X2P reset on MAC blocks, and registers link event callbacks.
- CGX link callbacks run in interrupt context through `cgx_lmac_postevent()`, enqueue an event under `cgx_evq_lock`, and schedule `cgx_evhandler_task()`.
- `cgx_evhandler_task()` drains queued events and calls `cgx_notify_pfs()`, which sends a `CGX_LINK_EVENT` mailbox-up message to PFs that enabled notifications or logs link state otherwise.
- Start/stop IO uses `rvu_cgx_start_stop_io()` to count PF/VF users of a mapped MAC and only toggles hardware RX/TX when the first user starts or the last user stops.
- Mailbox MAC operations first validate PF mapping and permissions, resolve PF to CGX/LMAC, fetch `mac_ops`, and either call CGX core helpers or generic MAC callbacks that may be backed by RPM.
- PTP RX enable configures MAC timestamp prepend, updates NPC KPU timestamp parse action, records cleanup state in `pfvf->hw_rx_tstamp_en`, and informs MCS about the 8-byte RX header.
- Pause and PFC configuration prevent conflicting 802.3x/PFC modes, verify PF/VF flow-control ownership under `rvu->rsrc_lock`, and call MAC callbacks.

## Dependencies

- `rvu.h` supplies RVU state, mailbox declarations, PF/VF helpers, NPC/NIX/MCS prototypes, and synchronization fields.
- `cgx.h` and `lmac_common.h` supply CGX/RPM device access, `struct mac_ops`, link state, MAC address and feature helpers, and event registration.
- `rvu_reg.h`, `rvu_trace.h`, and `rvu_npc_hash.h` supply register definitions, tracepoints, and exact-match integration.
- Mailbox structures and operation IDs come through `mbox.h` via `rvu.h`.

## Integration Points

- `rvu.c` calls `rvu_cgx_init()`, `cgx_start_linkup()`, `rvu_cgx_exit()`, `rvu_mac_reset()`, and CGX helper functions during resource setup, runtime IO changes, FLR, and cleanup.
- RPM devices integrate through `struct mac_ops`; `rvu_cgx.c` does not need to know whether the backing MAC is CGX or RPM for most operations.
- NPC integration supplies pkind allocation, timestamp parse action updates, exact-match MAC table support, default MCAM entries, and cumulative NIX stats.
- MCS integration tracks PTP RX header changes with `rvu_mcs_ptp_cfg()`.
- PF drivers receive link changes through AF-to-PF mailbox-up messages allocated by generated `otx2_mbox_alloc_msg_cgx_link_event()`.

## Risks

- Permission checks intentionally allow only mapped PFs for most CGX configuration; relaxing this would let VFs or unmapped PFs change shared MAC state.
- Link event delivery holds `mbox_lock` while waiting for mailbox-up completion, so mailbox ordering and response behavior matter for avoiding stalls.
- PF-to-LMAC mapping assumes one PF per LMAC when using `cgxlmac_to_pf()`. Future sharing models would need map handling changes.
- Exact-match support bypasses several legacy CGX DMAC-filter helpers; mixed paths must stay consistent.
- `rvu_cgx_start_stop_io()` keeps shared user counts. Errors while toggling hardware must correctly revert counts to avoid stuck MAC enablement.

## Test/Build Signals

- Build signal: generated mailbox-up allocator functions from `MBOX_UP_CGX_MESSAGES` and mailbox handlers from `MBOX_MESSAGES` must match message definitions.
- Init signal: RVU probe should map CGX/RPM LMACs to PFs, allocate pkinds, register event callbacks, and start link-up without errors on systems with CGX devices.
- Mailbox signal: mapped PFs should successfully start/stop RX/TX, read stats/FEC/link info, manage MAC filters, configure pause/PFC, and enable link events; unmapped PFs and VFs should get permission or not-mapped responses.
- Event signal: link changes should enqueue, drain, and deliver `CGX_LINK_EVENT` messages to PFs with notifications enabled.
- FLR signal: `rvu_mac_reset()` should reset mapped MAC state and clear PF-requested loopback/PFC state through the active MAC backend.
