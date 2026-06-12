# Research: sources/linux/drivers/usb/host/uhci-hub.c

## Purpose
`uhci-hub.c` implements UHCI virtual root-hub behavior. It reports hub and port status to usbcore, translates UHCI port-status-control bits into USB hub status fields, handles port reset/suspend/resume feature requests, manages auto-stop when no ports are active, and copes with UHCI-specific resume signaling limitations.

## Important APIs and Data Structures
- `root_hub_hub_des` is the static base hub descriptor, adjusted for detected port count.
- `UHCI_RH_MAXCHILD`, `WZ_BITS`, `RWC_BITS`, and `SUSPEND_BITS` encode port limits and port-register write semantics.
- `any_ports_active()` and `get_hub_status_data()` summarize connection/change state across ports.
- `CLR_RH_PORTSTAT()` and `SET_RH_PORTSTAT()` are write helpers that preserve reserved/write-zero bits and clear write-one-to-clear bits correctly.
- `uhci_finish_suspend()`, `wait_for_HP()`, and `uhci_check_ports()` complete resume/reset timeouts and quirk handling.
- `uhci_hub_status_data()` and `uhci_hub_control()` are the HCD root-hub callbacks.

## Control Flow
Hub status polling scans the schedule first, rejects inaccessible/dead hardware, checks pending port reset/resume completions, builds the port-change bitmap, and then advances the UHCI root-hub state machine. Suspended hubs request resume on status changes; auto-stopped hubs wake on changes; running hubs move to `RUNNING_NODEVS` when idle, then auto-stop after one second if no active ports remain and the HP reset-delay quirk is absent.

Hub control handles USB standard hub requests. `GetPortStatus` reads the port register, normalizes active-low overcurrent when needed, combines hardware bits with software suspend-change state, and writes little-endian USB status/change words. `SetPortFeature` starts suspend, reset, or no-op power. `ClearPortFeature` clears enable/change bits, starts resume signaling for suspend clear, or ends software change state. Reset and resume completion are driven by timeouts checked in later status polls.

## Dependencies
This file depends on `uhci-hcd.h` definitions and common functions from `uhci-hcd.c` such as `suspend_rh()`, `wakeup_rh()`, and `uhci_scan_schedule()`. It uses usbcore root-hub helpers, timers via `jiffies`, and the global `ignore_oc` module parameter from `uhci-hcd.c`.

## Integration Points
`uhci-hub.c` is textually included into `uhci-hcd.c`, and its two main functions are installed in every UHCI `hc_driver` by PCI, GRLIB, and platform glue. It updates `struct uhci_hcd` fields including `rh_state`, `port_c_suspend`, `resuming_ports`, `ports_timeout`, `auto_stop_time`, and quirk flags.

## Risks
Port register writes must avoid setting reserved and write-one-to-clear bits accidentally; the helper macros are central to that. UHCI has no C_RESET reporting, so reset status is synthesized only through timing and enable/change handling. Overcurrent polarity is vendor-specific and can cause false status changes unless `ignore_oc` or `oc_low` are correct. Resume signaling requires polling because UHCI does not automatically stop it after 20 ms.

## Test and Build Signals
Runtime validation includes correct root hub descriptor port count, successful connect/disconnect change reporting, port reset completion, suspend/resume behavior, auto-stop/wakeup behavior, and no overcurrent log noise on known-problem boards. Build coverage is through any UHCI HCD configuration because this file is included by the common core.
