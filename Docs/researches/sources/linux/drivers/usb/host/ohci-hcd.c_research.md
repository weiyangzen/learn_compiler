# Research: sources/linux/drivers/usb/host/ohci-hcd.c

## Purpose
`ohci-hcd.c` is the shared USB 1.1 OHCI host-controller implementation. It owns the generic `struct hc_driver`, controller initialization and run/stop sequencing, URB entry points, interrupt handling, watchdog recovery, suspend/resume helpers, and the module registration path for built-in bus glue variants.

## Important APIs/data structures
- Exports `ohci_setup()`, `ohci_init_driver()`, `ohci_restart()`, `ohci_suspend()`, and `ohci_resume()` for bus-specific drivers.
- Registers generic callbacks through `ohci_hc_driver`: `.irq`, `.reset`, `.start`, `.stop`, `.urb_enqueue`, `.urb_dequeue`, `.endpoint_disable`, root-hub callbacks, PM callbacks, and OTG port reset.
- Uses `struct ohci_hcd`, `struct ed`, `struct td`, and `urb_priv_t` from `ohci.h`, with implementation pulled in from `ohci-hub.c`, `ohci-mem.c`, and `ohci-q.c`.
- Module parameters `distrust_firmware` and `no_handshake` influence root-hub power trust and BIOS/SMM ownership handoff.

## Control flow
Probe glue creates a `usb_hcd`, maps registers, then calls `usb_add_hcd()`, which reaches `ohci_setup()` and `ohci_start()`. `ohci_setup()` initializes per-HCD state and memory; `ohci_start()` calls `ohci_run()` to reset the controller, program HCCA/schedules, configure root-hub power, and enable interrupts. URB submission enters `ohci_urb_enqueue()`, which allocates ED/TD state, schedules the ED if needed, and calls `td_submit_urb()`. IRQs enter `ohci_irq()`, which handles unrecoverable errors, root-hub status changes, resume detect, done-list writeback, and unlink completion through `ohci_work()`. Stop, restart, suspend, and resume paths quiesce schedules, reset hardware, and preserve or rebuild software queues as needed.

## Dependencies
Depends on Linux USB HCD core, DMA/coherent allocation, timers, workqueues, debugfs, genalloc local memory, PCI quirk helpers, and architecture I/O primitives. It directly includes local OHCI implementation files and conditionally includes SA1111, PPC-OF, PS3, and SM501 glue when configured.

## Integration points
Bus glue drivers call `ohci_init_driver()` to clone and optionally override the generic HCD driver. USB core calls the HCD callbacks for URB and hub operations. `ohci_irq()` is the shared hardware interrupt path. Debugfs is rooted under `usb_debug_root/ohci`. PCI quirks influence flags consumed by queue, hub, endian, and recovery code.

## Risks
URB unlink and done-list handling are concurrency-sensitive because completions may re-enter the HCD while the lock is temporarily dropped. Hardware quirks can change reset timing, endian behavior, root-hub power semantics, or watchdog assumptions. `ohci_restart()` must preserve enough pending URB state to give back requests cleanly after controller loss. Incorrect interrupt masking can leave root-hub changes or TD completions unprocessed.

## Test/build signals
Build coverage requires OHCI HCD plus representative bus glue configs such as PCI, platform, SA1111, PPC-OF, PS3, and SM501. Runtime signals include successful enumeration of full/low-speed devices, interrupt and bulk traffic, root-hub connect/disconnect events, suspend/resume, controller removal, debugfs creation/removal, and watchdog-free operation under sustained URB load.
