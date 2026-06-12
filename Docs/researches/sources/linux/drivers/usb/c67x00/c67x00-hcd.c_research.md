# Research: sources/linux/drivers/usb/c67x00/c67x00-hcd.c

## Purpose
This file implements the USB host-controller driver layer for a C67X00 SIE running in host mode. It registers a USB 1.1 HCD, implements root-hub operations, handles SIE interrupt messages, and wires URB scheduling callbacks to the scheduler.

## Important APIs and Data Structures
The central structure is `struct c67x00_hcd`, reached from `usb_hcd.hcd_priv`. `c67x00_hub_des` is the fixed two-port root-hub descriptor. `c67x00_hub_status_data()` and `c67x00_hub_control()` implement root-hub status and requests using low-level USB status/control registers. `c67x00_hc_driver` supplies HCD lifecycle, URB enqueue/dequeue, endpoint disable, frame-number, and root-hub callbacks.

## Control Flow
`c67x00_hcd_probe()` creates an HCD, initializes C67x00 private lists and buffer/TD base addresses, initializes the host port, starts the scheduler, adds the HCD to USB core, enables wakeup, and installs the SIE IRQ callback. SIE interrupts call `c67x00_hcd_irq()`, which kicks the scheduler on TD-list completion or SOF/EOP events and clears SOF/EOP status. Root-hub control requests read, clear, reset, or report port state through low-level helpers. Remove stops the scheduler, removes the HCD, and drops the HCD reference.

## Dependencies
The file depends on USB HCD core, C67x00 low-level HPI helpers, scheduler functions declared in `c67x00-hcd.h`, and shared constants from `c67x00.h`.

## Integration Points
It is called by `c67x00-drv.c` for host-mode SIEs and registers the bus with USB core through `usb_add_hcd()`. URB scheduling is delegated to `c67x00-sched.c` through `c67x00_urb_enqueue()`, `c67x00_urb_dequeue()`, `c67x00_endpoint_disable()`, and scheduler start/stop/kick functions.

## Risks
Root-hub support is minimal: power is always reported enabled and many hub features are no-ops. The driver uses polling root-hub support and explicit scheduler kicks, so missed interrupt/status transitions can stall work. Removal assumes scheduler stop safely quiesces active transfers.

## Test and Build Signals
Build coverage requires USB HCD and the C67x00 composite object. Runtime tests include HCD registration, root-hub enumeration, connect-change reporting, port reset, frame-number reads, URB enqueue/dequeue through the scheduler, and removal while devices are attached.
