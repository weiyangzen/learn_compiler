# Research: sources/linux/drivers/usb/dwc2/core_intr.c

## Purpose
`core_intr.c` implements common DWC2 interrupt handling for events shared by host and device modes: mode mismatch, OTG negotiation, connector-ID changes, session requests, wakeup/resume, disconnect, suspend, LPM L1, port interrupts observed in device mode, and GPWRDN hibernation interrupts.

## Important APIs/Data Structures
- Public entry points are `dwc2_wakeup_from_lpm_l1` and `dwc2_handle_common_intr`.
- Static handlers include `dwc2_handle_usb_port_intr`, `dwc2_handle_mode_mismatch_intr`, `dwc2_handle_otg_intr`, `dwc2_handle_conn_id_status_change_intr`, `dwc2_handle_session_req_intr`, `dwc2_handle_wakeup_detected_intr`, `dwc2_handle_disconnect_intr`, `dwc2_handle_usb_suspend_intr`, `dwc2_handle_lpm_intr`, and `dwc2_handle_gpwrdn_intr`.
- `GINTMSK_COMMON` defines the common interrupt mask set consumed by `dwc2_read_common_intr`.
- The handlers update `hsotg->op_state`, `hsotg->lx_state`, `hsotg->frame_number`, `hsotg->hibernated`, `hsotg->bus_suspended`, and power-state flags.

## Control Flow
`dwc2_handle_common_intr` takes `hsotg->lock`, rejects a dead controller, records the current frame number from `DSTS` or `HFNUM`, masks `GINTSTS` with `GINTMSK` and global interrupt enable, handles hibernated GPWRDN interrupts first, then dispatches individual common bits. OTG handlers may start or disconnect the HCD and update A/B host/peripheral states. Suspend paths enter partial power-down, hibernation, or clock gating before notifying gadget suspend. Wake paths exit L1/L2 low-power states, optionally resume gadget callbacks, schedule PHY reset work, or arm a wake timer.

## Dependencies
This file depends on DWC2 register definitions and shared state from `core.h`, host declarations from `hcd.h`, Linux IRQ/spinlock/delay/I/O APIs, and USB host/gadget functions declared in `core.h`. It uses `call_gadget`, which conditionally releases and reacquires `hsotg->lock` around gadget driver callbacks.

## Integration Points
The IRQ line installed by platform/PCI code should call `dwc2_handle_common_intr` for common interrupt bits. Host code integrates through `dwc2_hcd_start`, `dwc2_hcd_disconnect`, `dwc2_hcd_connect`, port power changes, and wake timers. Gadget code integrates through disconnect, suspend/resume callbacks, LPM setup, testable device connection state, and low-power entry/exit helpers. DRD behavior integrates through connector-ID workqueue scheduling.

## Risks
Interrupt handlers manipulate hardware state under spinlock but intentionally drop the lock around HCD/gadget callbacks, so state may change across those calls. Missing or stale interrupt clears can cause storms; the code explicitly clears each handled status bit. LPM L1 wake has timeout/failure paths and reinitializes gadget LPM on failure. Hibernation GPWRDN handling can reinitialize core/host/gadget paths from interrupt context-sensitive flows. Host-side LPM wake is not implemented in `dwc2_wakeup_from_lpm_l1`.

## Test/Build Signals
Runtime signals include IRQ_HANDLED returns for common events, no "Controller is dead" warnings, correct frame-number updates, successful cable role transitions, suspend/resume callbacks, GPWRDN hibernation exit, and no repeated restore/interrupt storms. Build signals require host, gadget, and dual-role configurations because many called functions become stubs in single-mode builds.
