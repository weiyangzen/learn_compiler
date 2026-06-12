# Research: sources/linux/drivers/usb/host/ehci-dbg.c

## Purpose
This file provides EHCI debugging helpers and optional debugfs views for controller registers, async schedules, periodic schedules, and bandwidth allocation. It is part of the `ehci-hcd.c` translation unit and compiles into real code only when `CONFIG_DYNAMIC_DEBUG` is enabled; otherwise it supplies stub functions.

## Important APIs and Data Structures
- `dbg_hcs_params()`, `dbg_hcc_params()`, `dbg_status()`, `dbg_cmd()`, and `dbg_port()` format EHCI capability, command, status, interrupt, and port registers.
- `dbg_qtd()`, `dbg_qh()`, `dbg_itd()`, and `dbg_sitd()` dump EHCI transfer descriptors and schedule elements.
- `struct debug_buffer` stores a lazily filled debugfs read buffer, USB bus pointer, fill callback, mutex, and allocation size.
- Debugfs file operations expose `async`, `bandwidth`, `periodic`, and `registers` files under each EHCI bus debug directory.
- `create_debug_files()` and `remove_debug_files()` attach or remove per-bus debugfs files.

## Control Flow
- With dynamic debug enabled, the file defines formatting helpers and debugfs open/read/release paths.
- Each debugfs open allocates a `debug_buffer` with a file-specific fill function; reads lazily allocate `output_buf`, fill it once under a mutex, and serve it through `simple_read_from_buffer()`.
- `fill_async_buffer()` walks the async QH ring and unlink list under `ehci->lock`.
- `fill_bandwidth_buffer()` dumps high-speed bandwidth, transaction translator bandwidth tables, and periodic schedule reservations.
- `fill_periodic_buffer()` walks the periodic schedule with a small seen-cache to avoid expanding repeated entries forever.
- `fill_registers_buffer()` prints controller identity, PCI ownership when relevant, core registers, port registers, debug-port state, unlink state, and optional stats.
- When dynamic debug is disabled, no-op stubs preserve call sites in `ehci-hcd.c`.

## Dependencies
- Must be included after `ehci.h` and core EHCI helper declarations from `ehci-hcd.c`.
- Uses debugfs, vmalloc, mutexes, USB bus/HCD conversion, EHCI lock state, schedule data structures, and register accessors.
- Calls `compute_tt_budget()`, which is forward-declared in `ehci-hcd.c` and implemented in EHCI scheduling code included later.

## Integration Points
- `ehci-hcd.c` includes this file before core lifecycle code so debug functions are available during setup, reset, run, and stop paths.
- `ehci_run()` calls `create_debug_files()` after the HCD starts; `ehci_stop()` calls `remove_debug_files()`.
- The EHCI module init creates the root `debugfs` directory when dynamic debug is enabled.
- Debugfs output is diagnostic only and must not mutate controller state beyond reading registers and walking protected lists.

## Risks
- Debugfs walkers inspect live hardware and software schedules; missing locking would risk use-after-free or inconsistent traversal.
- Output buffers are fixed-size snapshots; long schedules can be truncated, so debug output should not be treated as complete evidence in large systems.
- `fill_registers_buffer()` avoids register reads when hardware is inaccessible; new debug paths must preserve that PM safety rule.
- The file is included into another C file, so static names and helper prototypes must not conflict with the rest of the EHCI compile unit.
- Formatting helpers decode many bitfields; stale bit definitions can mislead debugging without affecting runtime behavior.

## Test and Build Signals
- Compile coverage needs `CONFIG_DYNAMIC_DEBUG`; the stub path is covered when it is disabled.
- Debugfs runtime validation should confirm per-bus `async`, `bandwidth`, `periodic`, and `registers` files appear after controller start and disappear after stop.
- Reading debugfs files with active bulk, interrupt, and isochronous traffic should not WARN, deadlock, or dereference freed schedule entries.
- PM validation should read `registers` while the HCD is suspended and confirm it reports no register access rather than touching hardware.
