# Research: sources/linux/drivers/usb/host/ohci-dbg.c

## Purpose

`ohci-dbg.c` provides debug and debugfs support for the generic OHCI host-controller driver. It formats OHCI controller registers, root-hub state, endpoint descriptors, transfer descriptors, async schedules, and periodic schedules for logs or read-only debugfs files. It is diagnostic support code and does not drive hardware scheduling directly.

## Important APIs and Data Structures

- Formatting macros `edstring()`, `pipestring()`, `ohci_dbg_sw()`, and `ohci_dbg_nosw()` route output either to an in-memory page buffer or to `ohci_dbg()`.
- Register dump helpers include `ohci_dump_intr_mask()`, `maybe_print_eds()`, `hcfs2string()`, `rh_state_string()`, `ohci_dump_status()`, `ohci_dump_roothub()`, and `ohci_dump()`.
- Descriptor dump helpers include `ohci_dump_td()` for transfer descriptors and `ohci_dump_ed()` for endpoint descriptors.
- `struct debug_buffer` owns one debugfs read buffer: fill callback, OHCI pointer, mutex, byte count, and one allocated page.
- Debugfs file operations are defined for `async`, `periodic`, and `registers`. Open handlers allocate a `debug_buffer`; reads call `debug_output()`; release calls `debug_close()`.
- `fill_async_buffer()` dumps control and bulk lists through `show_list()`.
- `fill_periodic_buffer()` walks the periodic schedule table, prints load and endpoint details, and uses a `seen` array capped by `DBG_SCHED_LIMIT` to avoid repeatedly expanding shared schedule chains.
- `fill_registers_buffer()` prints controller identity, product information, major OHCI registers, frame timing registers, hub poll timer state, and root-hub status.
- `create_debug_files()` and `remove_debug_files()` create/remove per-bus debugfs entries below the OHCI debug root.

## Control Flow

For log-style dumps, callers invoke `ohci_dump()` or descriptor-specific dump helpers while holding the required locks where noted. These functions read OHCI registers and software descriptors, decode bitfields, and emit formatted debug lines through `ohci_dbg()`.

For debugfs, `create_debug_files()` creates a directory named after the USB bus and installs read-only `async`, `periodic`, and `registers` files. Opening a file attaches a `debug_buffer` with the appropriate fill function. The first read calls `fill_buffer()`, which allocates one zeroed page and invokes the fill callback. `debug_output()` serializes buffer fill with a mutex and then uses `simple_read_from_buffer()` for userspace reads. Closing the file frees the page and buffer.

Schedule snapshots take the OHCI spinlock while walking live software schedule structures. Register snapshots also hold the spinlock and skip register access if `HCD_HW_ACCESSIBLE()` is false, reporting suspended state instead.

## Dependencies

This file is designed to be included from or compiled with the generic OHCI driver context and depends on definitions from `ohci.h`: `struct ohci_hcd`, `struct ohci_regs`, `struct ed`, `struct td`, OHCI register bit macros, conversion helpers like `hc32_to_cpu()`, register accessors like `ohci_readl()`, schedule constants such as `NUM_INTS`, and logging helper `ohci_dbg()`.

It also depends on Linux debugfs, file operations, mutexes, spinlocks, page allocation, list traversal, user-copy read helpers, and USB HCD state helpers such as `ohci_to_hcd()`, `HCD_HW_ACCESSIBLE()`, and `HCD_POLL_RH()`.

## Integration Points

- The debugfs entries are per OHCI bus and are rooted under `ohci_debug_root`, which is expected to be initialized by the surrounding OHCI core.
- `ohci->debug_dir` stores the created directory for later recursive removal.
- The async and periodic views expose internal software schedules, making them useful for diagnosing stuck URBs, endpoint descriptor state, queue lengths, and periodic load distribution.
- The registers view integrates hardware register state and software HCD identity, making it a primary snapshot for suspend, root-hub, and interrupt-mask debugging.
- The dump helpers can be called by other OHCI code paths for targeted logging without going through debugfs.

## Risks

- Output is limited to one page per debugfs file. Large schedules can be truncated silently by `scnprintf()` size exhaustion.
- Schedule snapshots are live and diagnostic only; they can be stale immediately after locks are released.
- `fill_periodic_buffer()` caps unique expanded EDs at `DBG_SCHED_LIMIT`. More complex periodic schedules will stop adding new EDs to the seen table and may repeat or abbreviate details.
- Debug register access must respect `HCD_HW_ACCESSIBLE()`. Accessing registers while suspended would be unsafe, and this file explicitly avoids it in the register view.
- The code exposes kernel pointer values in debug output. That is consistent with low-level debugfs diagnostics but can be sensitive depending on kernel pointer restriction policy.
- `ohci_dump_ed()` requires the HCD spinlock when verbose output is requested because it walks TD lists while hardware/software may be updating queues.

## Test and Build Signals

- Build signals: successful compilation with the generic OHCI core, debugfs/file-operation definitions, and the allocator helpers used in this tree (`kzalloc_obj`, `kmalloc_objs`).
- Runtime debugfs signals: each OHCI controller gets `async`, `periodic`, and `registers` files under its bus directory; opening and reading them returns formatted data and closing frees buffers without leaks.
- Diagnostic signals: `registers` should show suspended text rather than touching registers when hardware is inaccessible; async/periodic views should remain consistent enough to identify ED/TD queues under the controller spinlock.
- Regression signals: no crashes when reading debugfs during active I/O, suspend, or controller removal; no buffer overrun despite large schedules; and debugfs entries disappear through `remove_debug_files()`.
