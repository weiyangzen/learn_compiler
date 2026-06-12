# Research: sources/linux/drivers/usb/host/ohci-hub.c

## Purpose
`ohci-hub.c` implements the OHCI root-hub interface used by usbcore. It translates hub class requests into OHCI root-hub register reads/writes, reports status-change bitmaps, handles port reset timing, and contains root-hub suspend/resume and autostop logic when PM is enabled.

## Important APIs/data structures
- Exports `ohci_hub_status_data()` and `ohci_hub_control()`.
- Provides `ohci_bus_suspend()` and `ohci_bus_resume()` through the generic HCD driver under `CONFIG_PM`.
- Uses root-hub register helpers and bit definitions from `ohci.h`, including `roothub_a()`, `roothub_b()`, `roothub_status()`, `roothub_portstatus()`, `RH_PS_*`, and `RH_HS_*`.
- Defines `OHCI_SCHED_ENABLES` and the wrap-aware `tick_before()` helper used by reset and queue code.

## Control flow
`ohci_hub_status_data()` builds the one- or two-byte change bitmap by reading root-hub status and every port status, clears/rechecks RHSC, and then updates polling/autostop state. `ohci_hub_control()` handles `ClearHubFeature`, `ClearPortFeature`, `GetHubDescriptor`, `GetHubStatus`, `GetPortStatus`, `SetHubFeature`, and `SetPortFeature`, writing OHCI-defined bits back to status registers. `root_port_reset()` repeatedly pulses reset until USB reset timing is satisfied. PM flow stops schedules, drains pending work, optionally suspends ports, enters global suspend, and later resumes, restores HCCA/list registers, re-enables interrupts, and restarts schedules.

## Dependencies
Depends on `ohci_hcd` state, register accessors, `update_done_list()` and `ohci_work()` from queue handling, USB hub descriptor definitions, PM helpers, jiffies/timing, and usbcore root-hub polling/resume APIs.

## Integration points
The generic HCD driver exposes this file through `.hub_status_data`, `.hub_control`, `.bus_suspend`, `.bus_resume`, and `.start_port_reset`. Platform drivers such as S3C2410 and PXA27x wrap or override hub operations for external power/overcurrent handling, then fall back to these shared functions.

## Risks
Root-hub interrupt behavior varies by controller; RHSC can be edge- or level-triggered, so polling and interrupt re-enable ordering is delicate. Suspend/resume must coordinate with schedule disabling and pending done/unlink work. Port reset timing is hardware- and scheduler-sensitive. Misreporting `num_ports` or power/overcurrent bits can lead usbcore to expose incorrect hub state.

## Test/build signals
Useful signals are correct hub descriptor contents, port power toggling, connect/disconnect change bits, reset completion, remote wakeup, PM suspend/resume, and no lost root-hub events when RHSC is disabled and polling is active. Build with and without `CONFIG_PM` and `CONFIG_USB_OTG` covers alternate code paths.
