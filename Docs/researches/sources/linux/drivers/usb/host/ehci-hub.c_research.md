# Research: sources/linux/drivers/usb/host/ehci-hub.c

## Purpose
This file implements EHCI root-hub behavior inside the `ehci-hcd.c` compile unit. It handles hub status-change reporting, hub-control requests, port power/reset/suspend/resume, companion-controller handoff, wakeup flag handling, and generic EHCI bus suspend/resume support.

## Important APIs and Data Structures
- `ehci_hub_status_data()` builds the USB core's root-hub status-change bitmap from EHCI port status registers.
- `ehci_hub_control()` handles Chapter 11 hub class requests such as `GetHubDescriptor`, `GetPortStatus`, `SetPortFeature`, and `ClearPortFeature`.
- `ehci_bus_suspend()`, `ehci_bus_resume()`, and `ehci_get_resuming_ports()` implement root-hub PM callbacks when `CONFIG_PM` is enabled.
- `ehci_adjust_port_wakeup_flags()` is exported for controller-level suspend/resume paths that need to reconcile root-hub wakeup policy.
- `ehci_relinquish_port()`, `ehci_port_handed_over()`, and `set_owner()` manage ownership transfer to OHCI/UHCI companion controllers.
- State is stored in `struct ehci_hcd` bitmaps/fields such as `bus_suspended`, `owned_ports`, `companion_ports`, `suspended_ports`, `resuming_ports`, `port_c_suspend`, and `reset_done[]`.

## Control Flow
- PM suspend first quiesces schedules, validates no remote-wakeup resume is in progress, marks active ports for suspend, programs wake bits, optionally enters TDI PHY low-power mode, halts the controller, and enables only wake-relevant interrupts.
- PM resume reinitializes frame-list and async pointers, restarts the controller, clears PHY low-power mode, resumes suspended ports for the USB resume interval, completes resume signaling, hands companion-owned ports back where needed, and reenables interrupts.
- `ehci_hub_status_data()` checks controller and per-port change indicators, handles resume timers, and reports one or two bytes depending on port count.
- `ehci_hub_control()` validates the request and port index, manipulates port status bits under `ehci->lock`, and uses timed `reset_done[]` state to complete resets and resumes from later `GetPortStatus` calls.
- Port reset completion either enables the port for high-speed EHCI handling or hands full/low-speed devices to a companion controller unless the controller has an integrated TT.
- `ehci_port_power()` writes `PORT_POWER` and invokes a platform-specific `port_power` callback if the HCD driver supplied one.

## Dependencies
- Included directly by `ehci-hcd.c`, depending on prior declarations for `ehci_quiesce()`, `ehci_halt()`, `ehci_handshake()`, debug helpers, timer helpers, unlink helpers, and schedule cleanup.
- Uses USB core root-hub APIs including `usb_hcd_poll_rh_status()`, `usb_hcd_start_port_resume()`, `usb_hcd_end_port_resume()`, `usb_hcd_resume_root_hub()`, and `usb_root_hub_lost_power()`.
- Optional OTG handling calls `otg_start_hnp()` for HNP on the OTG port.
- Depends on EHCI register/bit definitions from `ehci.h` and platform flags set by platform drivers.

## Integration Points
- `ehci_hc_driver` in `ehci-hcd.c` wires these functions into `.hub_status_data`, `.hub_control`, `.bus_suspend`, `.bus_resume`, `.relinquish_port`, `.port_handed_over`, and `.get_resuming_ports`.
- Platform wrappers can influence hub behavior by setting EHCI flags such as `has_tdi_phy_lpm`, `has_fsl_susp_errata`, `has_fsl_hs_errata`, `need_oc_pp_cycle`, `spurious_oc`, `no_selective_suspend`, and companion-port bitmaps.
- The USB hub core drives this file through root-hub control transfers and hub worker polling.
- Companion OHCI/UHCI controllers rely on correct `PORT_OWNER` handoff for non-high-speed devices.

## Risks
- Port status registers use write-one-to-clear bits; every write must mask `PORT_RWC_BITS` correctly to avoid losing change events.
- Reset and resume completion are split across time and later `GetPortStatus` calls, making `reset_done[]` and `resuming_ports` race-sensitive.
- Companion handoff must avoid leaving low/full-speed ports enabled on EHCI when a companion should own them.
- PM suspend/resume touches hardware while coordinating with interrupts, hrtimers, hub polling, and debug-port state; lock ordering and sleep points are critical.
- Overcurrent behavior is hardware-dependent; `ignore_oc`, `spurious_oc`, and `need_oc_pp_cycle` change how strongly the driver reacts.
- Test mode and debug-port handling can intentionally quiesce or deny port operations and should not be changed without USB compliance validation.

## Test and Build Signals
- Build coverage comes through `CONFIG_USB_EHCI_HCD`; PM-specific code needs `CONFIG_PM`.
- Enumeration tests should cover high-speed devices handled by EHCI and low/full-speed devices handed to companions.
- Root-hub tests should exercise port power, reset, suspend, resume, remote wakeup, disconnect, and overcurrent status-change reporting.
- PM tests should suspend/resume with attached high-speed devices, companion-owned devices, wakeup-enabled devices, and no devices.
- USB compliance/test-mode coverage should validate `USB_PORT_FEAT_TEST` and single-step set-feature paths when `CONFIG_USB_HCD_TEST_MODE` is enabled.
