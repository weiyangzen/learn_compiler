# Research: sources/linux/drivers/usb/host/uhci-debug.c

## Purpose
`uhci-debug.c` provides optional dynamic-debug and debugfs diagnostics for the UHCI host-controller driver. It formats controller registers, root-hub state, periodic load, frame-list entries, queue headers, transfer descriptors, and URB-private queues for developer inspection and failure logging.

## Important APIs and Data Structures
- `uhci_debugfs_root` is the debugfs directory root created by `uhci-hcd.c` when dynamic debug is enabled.
- `lprintk()` emits large formatted buffers line by line to avoid printk buffer issues.
- `uhci_show_td()`, `uhci_show_urbp()`, `uhci_show_qh()`, `uhci_show_status()`, and `uhci_sprint_schedule()` build textual state dumps.
- `struct uhci_debug` owns a snapshot buffer for debugfs reads.
- `uhci_debug_operations` implements open, llseek, read, and release for per-controller debugfs files.
- Stub inline versions are provided when `CONFIG_DYNAMIC_DEBUG` is disabled.

## Control Flow
When included into `uhci-hcd.c` with `CONFIG_DYNAMIC_DEBUG`, the UHCI module init creates `uhci_debugfs_root`, and `uhci_start()` creates a debugfs file for each controller if `UHCI_DEBUG_OPS` is defined. Opening the file allocates a `struct uhci_debug` and a 64 KiB buffer, takes `uhci->lock`, snapshots the schedule through `uhci_sprint_schedule()`, and then exposes the buffer through `simple_read_from_buffer()`. On controller halt errors, `uhci_irq()` can also call `uhci_sprint_schedule()` and `lprintk()` for diagnostic output.

## Dependencies
This file depends on `uhci-hcd.h` for register bits and UHCI structures, debugfs, kernel formatting helpers, MMIO/I/O accessors through `uhci_read*()`, and the global `debug` and `errbuf` symbols declared in `uhci-hcd.c`. It is not compiled as an independent translation unit in normal UHCI builds; it is textually included by `uhci-hcd.c`.

## Integration Points
The primary integration point is the per-controller debugfs file named after `hcd->self.bus_name` under `usb_debug_root/uhci`. The core driver calls debug helpers from start, release, and fatal IRQ paths. The queue and TD formatting is tightly coupled to `uhci_q.c` data structure invariants.

## Risks
Output is bounded but large; truncation is indicated with `...`. Since the file snapshots live controller data under `uhci->lock`, formatting cost increases lock hold time. The code dereferences QH, TD, and URB structures and assumes list integrity; corrupted schedule lists can make diagnostics risky. The dynamic-debug gating means code paths may be uncompiled in many configurations.

## Test and Build Signals
Build coverage requires `CONFIG_DYNAMIC_DEBUG` and preferably `CONFIG_DEBUG_FS` to compile the full debugfs path. Runtime validation includes creation of `/sys/kernel/debug/usb/uhci/<bus_name>`, readable schedule dumps, correct register names, and no allocation failures in debugfs open. Fatal-controller paths exercise `lprintk()` and schedule formatting.
