# Research: sources/linux/drivers/usb/host/fhci-hcd.c

## Purpose
`fhci-hcd.c` is the USB core and platform-driver entry point for the Freescale QUICC Engine FHCI USB host controller. It wires the FHCI private state into `struct hc_driver`, allocates controller-wide scheduling objects, initializes the QE USB parameter RAM and endpoint zero, handles Open Firmware probing/removal, and exposes URB enqueue/dequeue and endpoint-disable callbacks to the USB HCD core.

## Important APIs/Data Structures
- `struct hc_driver fhci_driver` advertises FHCI as an HCD with `.start`, `.stop`, `.urb_enqueue`, `.urb_dequeue`, `.endpoint_disable`, `.get_frame_number`, `.hub_status_data`, and `.hub_control`.
- `struct fhci_hcd` is allocated as `hcd_priv` and holds mapped QE USB registers, parameter RAM, GPIO descriptors, QE pins, a GTM timer, a spinlock, root-hub state, ED/TD free lists, and the low-level `struct fhci_usb`.
- `fhci_start_sof_timer()`, `fhci_stop_sof_timer()`, and `fhci_get_sof_timer_count()` manipulate the SOF timer path through QE USB registers and the GTM timer.
- `fhci_mem_init()`/`fhci_mem_free()` allocate and release the virtual root hub, controller endpoint lists, tasklet pointer, and initial pools of `MAX_TDS` and `MAX_EDS`.
- `fhci_usb_init()`, `fhci_create_lld()`, `fhci_usb_enable()`, and `fhci_usb_disable()` initialize, enable, and tear down the FHCI low-level object and endpoint zero.
- `of_fhci_probe()` and `of_fhci_remove()` bind the controller to device-tree platform devices with compatible `"fsl,mpc8323-qe-usb"`.

## Control Flow
Probe exits early when USB is disabled or the DT `mode` property is not host. It creates a USB HCD, maps controller registers, allocates QE multi-user RAM for FHCI PRAM, requests required input GPIOs and optional speed/power GPIOs, requests QE pins, obtains a 16-bit GTM timer and IRQ, parses the USB IRQ, parses QE clock names, configures the transceiver and initial clock, clears interrupts, then calls `usb_add_hcd()`.

When the USB core starts the HCD, `fhci_start()` allocates controller memory, creates `struct fhci_usb`, initializes QE USB registers/PRAM and endpoint zero, initializes the lock and virtual root hub, marks the HCD running, and enables the controller. `fhci_stop()` disables interrupts/controller state, frees endpoint zero and low-level state, then releases the controller-wide pools.

URB submission goes through `fhci_urb_enqueue()`: the callback computes how many FHCI TDs the URB needs, allocates `struct urb_priv` with a flexible TD pointer array, links the URB to the USB endpoint under `fhci->lock`, initializes URB status fields, and delegates transfer-specific TD construction to `fhci_queue_urb()`. Dequeue marks live URBs as `URB_DEL` and moves their ED to `FHCI_ED_URB_DEL` for later scheduler cleanup, or completes immediately if the port is disabled. Endpoint disable drains queued TDs, completes their URBs, recycles the ED, and clears `ep->hcpriv`.

## Dependencies
This file depends on Linux USB HCD APIs, platform-device and OF APIs, GPIO descriptors, QE USB/QE pin helpers, CPM/QE MURAM allocation, big-endian register accessors, GTM timer APIs, IRQ APIs, and the FHCI-local helpers declared in `fhci.h`. It calls into `fhci-hub.c`, `fhci-mem.c`, `fhci-tds.c`, `fhci-sched.c`, and `fhci-q.c`.

## Integration Points
- Built as part of the composite `fhci` object with `fhci-hub.o`, `fhci-q.o`, `fhci-mem.o`, `fhci-tds.o`, and `fhci-sched.o`.
- Provides the HCD callback table consumed by the USB core through `usb_create_hcd()`/`usb_add_hcd()`.
- Uses root-hub callbacks implemented in `fhci-hub.c` and interrupt processing implemented in `fhci-sched.c`.
- Device-tree integration expects register resources, IRQ, GPIO indexes, QE pin indexes, optional `hub-power-budget`, and `fsl,fullspeed-clock`/`fsl,lowspeed-clock`.

## Risks
- Error unwinding must stay aligned with resource acquisition order; missed cleanup can leak MURAM, timer IRQs, pin reservations, or HCD references.
- `fhci_usb_enable_interrupt()`/`fhci_usb_disable_interrupt()` use an interrupt nesting counter; unbalanced callers can leave hardware IRQs incorrectly enabled or disabled.
- URB TD count calculation and flexible-array allocation must match `fhci_queue_urb()` construction exactly; disagreement can overrun or leave uninitialized TD pointers.
- Probe depends on platform-specific QE clock, pin, GPIO, and MURAM behavior, so compile success is not enough to validate runtime correctness.

## Test/Build Signals
`drivers/usb/host/Makefile` includes this file in `fhci-y`, and `CONFIG_USB_FHCI_HCD` selects the FHCI driver when `QE_GPIO` and `QUICC_ENGINE` are available. Useful validation signals are successful FHCI-enabled kernel build, DT probe logs showing mapped registers and IRQ, successful `usb_add_hcd()`, root-hub enumeration, URB enqueue/dequeue under control/bulk/interrupt traffic, and clean remove/unbind without IRQ or MURAM leaks.
