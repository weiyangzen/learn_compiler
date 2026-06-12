# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_rep.c

## Purpose

This file implements AF-side support for RVU representor/eswitch mode. It forwards representor events to the representor PF, maps representor IDs to represented PF/VF functions, configures VLAN tagging used as an internal representor identifier, installs MCAM rules for representor-to-representee traffic, and exposes mailbox handlers used by PF/VF drivers.

## Important APIs/Data Structures

- `rvu_mbox_handler_rep_event_notify()` queues representor events received through mailbox messages.
- `rvu_rep_up_notify()` sends `rep_event_up_notify` messages through the AF-to-PF upward mailbox.
- `struct rep_evtq_ent`, `rvu->rep_evtq_head`, `rvu->rep_evtq_lock`, `rvu->rep_evt_work`, and `rvu->rep_evt_wq` form the asynchronous event queue.
- `rvu_rep_install_mcam_rules()` installs the representor MCAM rule set and initializes the event workqueue.
- `rvu_rep_update_rules()` enables or disables MCAM entries for one `pcifunc`.
- `rvu_mbox_handler_esw_cfg()` toggles `rvu->rep_mode`; `rvu_mbox_handler_get_rep_cnt()` builds `rvu->rep2pfvf_map`.
- VLAN helpers `rvu_rep_tx_vlan_cfg()`, `rvu_rep_rx_vlan_cfg()`, and `rvu_rep_get_vlan_id()` encode the representor ID into VLAN TCI.

## Control Flow

Event flow starts when a representor event mailbox message reaches `rvu_mbox_handler_rep_event_notify()`. The handler allocates an event queue entry with atomic allocation, appends it under `rep_evtq_lock`, and schedules `rvu_rep_wq_handler()`. The worker removes one entry at a time, updates cached MAC addresses on MAC change events, allocates an upward mailbox message for the representor PF, sends it, waits for response, and frees the queue entry.

Rule setup begins when eswitch mode causes `rvu_switch_enable()` to call `rvu_rep_pf_init()` and then `rvu_rep_install_mcam_rules()`. For each CGX-mapped PF and VF with an attached NIX LF, the file installs four rules: RX/TX for representor-to-representee and RX/TX for representee-to-representor. VLAN TCI distinguishes the representor ID and direction bit, and LBK channel forwarding carries traffic between functions.

## Dependencies

- Includes `rvu.h` and `rvu_reg.h`; relies on RVU core helpers for PF/VF lookup, NIX block selection, mailbox allocation, and MCAM programming.
- Calls NIX VLAN config and stats handlers, NPC install/delete flow handlers, and switch helper `rvu_switch_enable_lbk_link()`.
- Uses kernel workqueues, lists, spinlocks, mutexes, and Ethernet address helpers.

## Integration Points

- Integrated with `rvu_switch.c`: representor mode replaces the normal internal switch rule installation path and delegates rule updates back through `rvu_rep_update_rules()`.
- Integrated with PF representor drivers through upward mailbox events and `get_rep_cnt`/`esw_cfg` mailbox handlers.
- Integrated with NIX stats through `rvu_mbox_handler_nix_lf_stats()`, which lets representor users query or reset represented LF counters.
- Uses NIX VLAN tag insertion/stripping as the private metadata path for representor steering.

## Risks

- `rvu_rep_get_vlan_id()` returns zero if no mapping is found, so a bad map can collide with representor ID 0.
- Rule installation depends on MCAM entry accounting from `rvu_switch_enable()`; a mismatch between allocated entries and installed representor rules could overwrite or leave holes.
- Event handling uses `GFP_ATOMIC` allocation and a workqueue; sustained event pressure can drop events with `-ENOMEM`.
- Mailbox locking and wait ordering must remain consistent because upward notification waits while holding `rvu->mbox_lock`.
- VF representor rules are skipped when no NIX LF is attached, so attach/detach sequencing must rely on later rule update paths.

## Test/Build Signals

- Build signal: this file is pulled into the AF driver when RVU eswitch support is enabled and mailbox message macros generate the upward allocator.
- Runtime signal: `get_rep_cnt` returns the expected PF/VF map, eswitch enable allocates MCAM entries, LBK traffic reaches representor netdevs, and MAC/state changes arrive through upward events.
- Failure signal: missing representor traffic, repeated MCAM install errors, VLAN tag leakage, or stale MAC addresses indicate issues in rule or event paths.
