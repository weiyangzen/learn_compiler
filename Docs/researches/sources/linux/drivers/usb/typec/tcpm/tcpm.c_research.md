# Research: sources/linux/drivers/usb/typec/tcpm/tcpm.c

## Purpose
`tcpm.c` implements the Linux USB Type-C Port Manager and USB Power Delivery policy engine. It sits above a hardware-specific Type-C Port Controller driver exposed through `struct tcpc_dev`, translates CC/VBUS/PD events into the Type-C and USB-PD state machines, registers the Type-C port and partner objects with the Type-C class, negotiates source and sink power contracts, manages role swaps, and exposes sink-side power controls through a `power_supply`.

The file is intentionally central: TCPC drivers register one port with `tcpm_register_port()`, then notify this engine through exported event callbacks such as `tcpm_cc_change()`, `tcpm_vbus_change()`, `tcpm_pd_receive()`, and `tcpm_pd_transmit_complete()`.

## Important APIs/data structures
The main data structure is `struct tcpm_port`. It holds the registered device, `struct tcpc_dev *tcpc`, Type-C class objects, current power/data/VCONN roles, CC state, VBUS state, PD state, workqueue state, timers, completions, negotiated PD revision, PDO arrays, partner/cable identity, alternate-mode handles, PPS and SPR AVS state, and runtime firmware-derived timings.

The major enums are:

- `enum tcpm_state`, generated from `FOREACH_STATE`, covering unattached/attached source and sink states, try states, hard and soft reset states, PR/DR/VCONN/FR swap states, BIST, capability queries, error recovery, and cable identity discovery.
- `enum tcpm_ams`, generated from `FOREACH_AMS`, tracking the active Atomic Message Sequence such as power negotiation, soft reset, hard reset, role swaps, VDM discovery, and source/sink capability queries.
- `enum vdm_states`, which tracks the vendor-defined-message state machine.
- `enum pd_msg_request`, used to queue outbound control, data, and extended PD messages without immediately changing the current policy state.

The public TCPM API exported from this file includes:

- `tcpm_register_port()` and `tcpm_unregister_port()` for TCPC driver lifetime management.
- `tcpm_pd_receive()` for inbound PD messages from a TCPC.
- `tcpm_pd_transmit_complete()` for TCPC transmit completion status.
- `tcpm_cc_change()`, `tcpm_vbus_change()`, `tcpm_pd_hard_reset()`, `tcpm_sink_frs()`, `tcpm_sourcing_vbus()`, `tcpm_port_clean()`, `tcpm_port_error_recovery()`, and `tcpm_tcpc_reset()` for hardware or controller events.
- `tcpm_port_is_toggling()` as a small state query.

The Type-C class API surface is `tcpm_ops`, with handlers for `try_role`, `dr_set`, `pr_set`, `vconn_set`, `port_type_set`, `pd_get`, and `pd_set`. The alternate mode and cable callbacks are provided by `tcpm_altmode_ops` and `tcpm_cable_ops`.

## Control flow
Registration starts in `tcpm_register_port()`. It validates that the TCPC has mandatory callbacks, allocates `struct tcpm_port`, creates a FIFO kthread worker, initializes kthread work items and high-resolution timers, parses firmware capabilities, registers a power supply, registers USB-PD capability objects, registers the Type-C port, installs alternate-mode and cable ops, then calls `tcpm_init()`.

`tcpm_init()` invokes the hardware `tcpc->init()` callback, resets cached policy state, samples VBUS and CC state, chooses the default state from the configured port type and preferred role, and schedules an initial `PORT_RESET`. The policy engine then runs in `tcpm_state_machine_work()`, which serializes execution under `port->lock`, handles queued messages, applies delayed state transitions, and repeatedly calls `run_state_machine()` until the state stabilizes or a delayed transition is armed.

`run_state_machine()` is the core switch over `port->state`. For source operation it moves through `SRC_UNATTACHED`, `SRC_ATTACH_WAIT`, `SRC_ATTACHED`, `SRC_STARTUP`, source capabilities transmission, request validation, `SRC_TRANSITION_SUPPLY`, and `SRC_READY`. For sink operation it moves through `SNK_UNATTACHED`, `SNK_ATTACH_WAIT`, debounce, attach/startup/discovery, source capability wait, request construction, transition, and `SNK_READY`. It also handles Type-C try states, audio/debug accessory states, hard reset and soft reset recovery, power/data/VCONN/fast role swaps, BIST handling, capability queries, error recovery, contaminant checks, and SOP prime cable identity discovery.

Inbound PD packets are queued by `tcpm_pd_receive()` into `tcpm_pd_rx_handler()`. That worker drops duplicate message IDs, checks SOP prime eligibility, detects data-role mismatch, then dispatches to `tcpm_pd_data_request()`, `tcpm_pd_ctrl_request()`, or `tcpm_pd_ext_msg_request()`. These handlers update stored partner capabilities, negotiate PD revision, process Accept/Reject/Wait/PS_RDY/Reset/Swap messages, handle source/sink capability data, and start or interrupt AMS flows as required.

Hardware events use a bitmask in `port->pd_events`. Public notifiers set bits under `pd_event_lock` and queue `tcpm_pd_event_handler()`. The event worker samples TCPC callbacks such as `get_vbus()` and `get_cc()`, then routes changes into `_tcpm_pd_vbus_on()`, `_tcpm_pd_vbus_off()`, `_tcpm_pd_vbus_vsafe0v()`, `_tcpm_cc_change()`, `_tcpm_pd_hard_reset()`, or FRS/error/clean handling.

Role swaps from userspace or the Type-C class run through `tcpm_dr_set()`, `tcpm_pr_set()`, and `tcpm_vconn_set()`. These functions validate readiness, start the corresponding AMS, wait on `swap_complete`, and report status through `swap_status`.

## Dependencies
This file depends on Linux core primitives for locking, workers, timers, completions, debugfs, firmware properties, modules, and memory allocation. It depends heavily on USB Type-C and USB-PD headers: `linux/usb/tcpm.h`, `linux/usb/typec_altmode.h`, `linux/usb/pd.h`, `linux/usb/pd_vdo.h`, and related PD object helpers.

Runtime behavior depends on `struct tcpc_dev` callbacks supplied by a hardware-specific TCPC driver. Mandatory callbacks include VBUS and CC sensing/control, polarity and role configuration, PD RX enable, and PD transmission. Optional callbacks add auto VBUS discharge, FRS, BIST data, contaminant checks, and PD timing behavior.

Firmware dependencies are parsed from the TCPC fwnode. Important properties include role capabilities, `pd-disable`, source and sink PDO arrays, `op-sink-microwatt`, optional multiple capability nodes, sink VDO arrays, `pd-revision`, timing overrides, self-powered behavior, slow charger loop, and FRS current support.

## Integration points
The file integrates with the Type-C class through `typec_register_port()`, partner/cable/plug registration, data and power role updates, orientation updates, and alternate-mode registration. It integrates with USB role switching through `fwnode_usb_role_switch_get()` or `usb_role_switch_get()` and role changes in `tcpm_set_roles()`.

It integrates with the USB-PD class through `usb_power_delivery_register()` and capability registration for local and partner PDOs. It exposes charging and programmable power behavior through a registered `power_supply` named with the `tcpm-source-psy-` prefix, supporting USB type, online state, voltage, current, and input power reporting. Writable power-supply properties trigger PPS or SPR AVS activation and voltage/current renegotiation.

TCPC drivers integrate by embedding or owning a `struct tcpc_dev`, calling `tcpm_register_port()`, translating hardware interrupts into TCPM event callbacks, using `tcpm_pd_receive()` for decoded PD packets, and reporting transmit completion through `tcpm_pd_transmit_complete()`.

## Risks
The state machine is timing-sensitive and protocol-sensitive. Incorrect delayed transition handling, missed event bits, or unexpected state transitions can cause role swap hangs, hard reset loops, power loss on sink-only systems, or failure to detach cleanly.

The file intentionally diverges from strict PD behavior in a few interoperability cases, such as requesting source capabilities before hard reset after sink wait timeout and reducing PD revision after repeated source capability timeouts. Changes in these paths risk breaking real chargers or docks that rely on existing tolerant behavior.

Concurrency is controlled by `port->lock`, `swap_lock`, a spinlock for event bits, completions, kthread workers, and hrtimers. Deadlocks, missing completions, or freeing work/timer state during unregister are high-impact risks.

Power contract logic is broad: fixed PDOs, PPS APDOs, SPR AVS APDOs, operating sink power, auto VBUS discharge thresholds, and standby current rules all interact. Unit-level mistakes can expose unsafe voltage/current values to the TCPC or the power-supply interface.

SOP prime and alternate-mode handling depends on cable identity, VCONN role, negotiated revision, and VDM AMS state. Incorrect assumptions can drop cable messages, leave VDM state stuck busy, or register stale alternate modes.

## Test/build signals
Build signals include successful compilation of this file under USB Type-C/TCPM configurations, no missing `struct tcpc_dev` callback members, no undefined PD helper macros, and no Type-C or power-supply API signature mismatch.

Runtime signals include debugfs log traces for state transitions, successful Type-C port registration, power-supply registration, correct source and sink PDO validation, clean attach/detach transitions, and completion of role swaps without timeout. Useful scenario coverage includes source-only, sink-only, DRP toggling, non-PD Type-C current detection, PD fixed supply negotiation, PPS activation/deactivation, SPR AVS activation/deactivation, hard reset recovery, soft reset recovery, data/power/VCONN swaps, FRS, SOP prime cable discovery, and disconnect during active contracts.

