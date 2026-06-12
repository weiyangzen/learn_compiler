# Research: sources/linux/drivers/usb/host/uhci-hcd.c

## Purpose
`uhci-hcd.c` is the common UHCI USB 1.1 host-controller core. It initializes controller-wide data structures, builds the frame list and skeleton queue heads, manages root-hub power states, handles interrupts, exposes common HCD callbacks, and textually includes UHCI debug, queue, hub, and selected bus-glue files.

## Important APIs and Data Structures
- Module parameters `ignore_oc` and `debug` control overcurrent handling and dynamic diagnostics.
- `uhci_up_cachep` caches `struct urb_priv` allocations used by `uhci-q.c`.
- `uhci_frame_skel_link()` computes which skeleton interrupt QH each frame-list entry should reference.
- `finish_reset()`, `uhci_hc_died()`, `check_and_reset_hc()`, generic reset helpers, and `configure_hc()` handle controller state and register programming.
- `suspend_rh()`, `start_rh()`, and `wakeup_rh()` implement UHCI root-hub runtime and system power state transitions.
- `uhci_irq()` services hardware status and dispatches schedule scans or root-hub polling.
- `uhci_start()`, `uhci_stop()`, `uhci_rh_suspend()`, `uhci_rh_resume()`, `uhci_hcd_endpoint_disable()`, `uhci_hcd_get_frame_number()`, and `uhci_count_ports()` are core HCD operations.

## Control Flow
Module initialization allocates optional debug buffers, creates debugfs, creates the URB-private kmem cache, then registers selected platform and/or PCI bus drivers. Controller start allocates the coherent UHCI frame list, CPU mirror, TD and QH DMA pools, terminating TD, and skeleton QHs. It links skeleton queues, initializes every frame-list entry, writes the frame base/current frame registers through `configure_hc()`, marks the controller initialized, and starts the root hub.

Interrupt handling reads and clears `USBSTS`, ignores shared interrupts with only `HCH`, reports host-system/process/halted errors, marks dead controllers with `uhci_hc_died()` and `usb_hc_died()`, polls the root hub on resume-detect, or scans the schedule for normal completions. Power transitions use `suspend_rh()` to stop the controller with optional EGSM/RD wakeup support, and `wakeup_rh()` to issue global resume when necessary before restarting. Stop marks the controller dead when accessible, scans pending queues, synchronizes IRQs, deletes timers, and releases DMA/debug resources.

## Dependencies
This file depends on usbcore HCD APIs, DMA pools and coherent allocation, PCI headers for PCI builds, dynamic debug/debugfs, PM, DMI, and the common UHCI definitions in `uhci-hcd.h`. It textually includes `uhci-debug.c`, `uhci-q.c`, `uhci-hub.c`, and one or more bus glue files (`uhci-pci.c`, `uhci-grlib.c`, `uhci-platform.c`) based on configuration.

## Integration Points
Bus glue fills callback pointers in `struct uhci_hcd` for reset, check/reset, configure, and quirk checks. The included queue file provides URB operations used by each bus-specific `hc_driver`; the included hub file provides root-hub operations. Module init/exit registers PCI and/or platform drivers under compile-time macros and requires at least one bus glue provider.

## Risks
Several files are compiled by textual inclusion, so symbol scope and configuration order are tightly coupled. The root-hub suspend logic depends on controller/vendor quirk callbacks and can choose between interrupts and polling; bad quirk detection affects wakeup reliability. The driver relies on being polled often enough to expand the 10/11-bit frame number safely. Fatal hardware errors must unwind DMA schedules without normal hardware cooperation.

## Test and Build Signals
Build should cover at least one of PCI, GRLIB, or generic platform glue; otherwise the file emits `#error "missing bus glue for uhci-hcd"`. Runtime signals include DMA pool allocation success, detected port count, active root hub, correct frame-list programming, URB completion, and absence of "host controller halted", "process error", or "HCRESET not completed" warnings.
