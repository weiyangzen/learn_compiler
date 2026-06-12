# Research: sources/linux/drivers/usb/host/isp116x-hcd.c

## Purpose
`isp116x-hcd.c` implements a Linux USB HCD for Philips/NXP ISP1160/ISP1161 USB host controllers. It drives the chip through memory-mapped address/data registers, packs and unpacks ATL FIFO transfer descriptors, schedules control/bulk/interrupt URBs, implements a two-port root hub interface, supports debugfs register dumps, and provides platform-driver probe/remove and optional PM hooks.

## Important APIs/Data Structures
- `struct hc_driver isp116x_hc_driver` registers reset/start/stop, URB, endpoint, frame-number, root-hub, and suspend/resume callbacks.
- FIFO helpers `write_ptddata_to_fifo()`, `read_ptddata_from_fifo()`, `pack_fifo()`, and `unpack_fifo()` transfer PTDs and payloads between system memory and the chip ATL FIFO.
- `preproc_atl_queue()` builds `struct ptd` descriptors from active URBs, and `postproc_atl_queue()` interprets PTD completion codes.
- `start_atl_transfers()` selects periodic then async transfers for a frame; `finish_atl_transfers()` reads completed FIFO content.
- `isp116x_urb_enqueue()`, `isp116x_urb_dequeue()`, and `isp116x_endpoint_disable()` are the USB-core request callbacks.
- Root hub callbacks are `isp116x_hub_status_data()`, `isp116x_hub_descriptor()`, `root_port_reset()`, and `isp116x_hub_control()`.
- Lifecycle functions include `isp116x_sw_reset()`, `isp116x_reset()`, `isp116x_start()`, `isp116x_stop()`, `isp116x_probe()`, and `isp116x_remove()`.

## Control Flow
Probe obtains two MMIO resources for address/data registers plus one IRQ, reserves/maps both register windows, creates the USB HCD, initializes `struct isp116x` state and the async list, validates platform data and delay support, then calls `usb_add_hcd()`. HCD reset performs software reset and waits for the clock-ready interrupt bit. HCD start verifies chip ID, configures ATL/ITL buffer lengths, hardware polarity/interrupt/overcurrent settings from platform data, root-hub descriptors, interrupts, frame interval, and operational state.

URB enqueue rejects isochronous transfers, allocates an endpoint object if needed, links the URB to the endpoint, configures endpoint direction and PID state, schedules async control/bulk endpoints on a list, and balances interrupt endpoints across a periodic tree. `start_atl_transfers()` chooses interrupt transfers from the current periodic branch, then fills remaining frame budget with async transfers, builds PTDs, and writes ATL FIFO. IRQ handling disables chip interrupts, reads/acks microprocessor and OHCI-like interrupt status, finishes ATL transfers, handles root-hub changes/unrecoverable errors/remote wakeup, starts new transfers, and restores interrupt enables.

Completion decodes PTD condition codes, updates toggles, handles short packets and control status stage, retries limited errors, finishes URBs with `usb_hcd_giveback_urb()`, and deschedules idle endpoints from async or periodic schedules.

## Dependencies
This file depends on `isp116x.h` for registers, PTD bitfields, private structs, register access helpers, and debug helpers. It uses Linux USB HCD APIs, platform devices, MMIO, IRQs, debugfs/seq_file, spinlocks, timers, PM, and board platform data from `<linux/usb/isp116x.h>`.

## Integration Points
- Built as `isp116x-hcd.o` under `CONFIG_USB_ISP116X_HCD`.
- Exposes module alias `"platform:isp116x-hcd"` for platform-device binding.
- Board files or DT-to-platform glue must provide platform data including delay callback and hardware polarity options.
- Root-hub status integrates with USB core polling/timer behavior, including delayed handling after resume or root-hub status changes.

## Risks
- Isochronous transfers are explicitly unsupported and return `-ENXIO`.
- The driver relies on platform-specific register access delays; missing or inaccurate delay callbacks can make hardware communication unreliable.
- ATL FIFO packing has strict 32-bit padding and special last-IN/last-OUT behavior; off-by-one length errors can desynchronize FIFO parsing.
- Error handling, toggle correction, and underrun semantics are intricate and USB-protocol-sensitive.
- Probe error labels release mapped resources manually; resource-order regressions can leak reservations or unmap invalid pointers.

## Test/Build Signals
Kconfig says this driver depends on `HAS_IOMEM`, does not support isochronous transfers, and builds as module `isp116x-hcd`. The source comment reports passing usbtests 1-14 historically. Practical validation includes successful probe with valid chip ID, root-hub port power/reset/status operations, control/bulk/interrupt transfers, unlink while active, debugfs register display, suspend/resume where configured, and clean remove/unbind.
