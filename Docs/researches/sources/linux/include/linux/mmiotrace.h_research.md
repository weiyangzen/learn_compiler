# Research: sources/linux/include/linux/mmiotrace.h

## Purpose
This header defines the kernel MMIO tracing interface, including kmmio probe callbacks, optional tracing hooks for ioremap/iounmap and page faults, and trace record formats for MMIO reads/writes and mappings.

## Important APIs/data structures
- `kmmio_pre_handler_t` and `kmmio_post_handler_t` are callbacks around MMIO probe handling.
- `struct kmmio_probe` stores probe list linkage, address range, pre/post handlers, and private data.
- Probe lifecycle APIs include `register_kmmio_probe()`, `unregister_kmmio_probe()`, `kmmio_init()`, and `kmmio_cleanup()`.
- With `CONFIG_MMIOTRACE`, `is_kmmio_active()`, `kmmio_handler()`, `mmiotrace_ioremap()`, `mmiotrace_iounmap()`, and `mmiotrace_printk()` provide active tracing hooks; otherwise they are no-op stubs.
- `enum mm_io_opcode`, `struct mmiotrace_rw`, and `struct mmiotrace_map` define trace event payloads.
- Trace control APIs include `enable_mmiotrace()`, `disable_mmiotrace()`, `mmio_trace_rw()`, `mmio_trace_mapping()`, and `mmio_trace_printk()`.

## Control flow
When tracing is enabled, ioremap/iounmap paths notify mapping creation and removal, page faults in probed MMIO ranges call `kmmio_handler()`, and read/write events are emitted through trace record helpers. When disabled at build time, inline stubs return inactive or do nothing while preserving call sites.

## Dependencies
The header includes base types and list support, and forward-declares `kmmio_probe` and `pt_regs`. It uses `resource_size_t`, `__iomem`, and printf format annotations from included kernel type infrastructure.

## Integration points
MMIO tracing integrates with page-fault handling, ioremap/iounmap code, trace infrastructure in `kernel/trace/trace_mmiotrace.c`, and clients that register kmmio probes or insert markers.

## Risks
Probe address ranges and mapping IDs must be accurate or trace output becomes misleading. Page-fault handling must not introduce recursion or excessive overhead. No-op stubs mean callers must not depend on tracing side effects when `CONFIG_MMIOTRACE` is disabled.

## Test/build signals
Build with and without `CONFIG_MMIOTRACE`. Runtime signals include enabling/disabling tracing, registering probes, tracing ioremap/iounmap events, recording read/write widths and physical addresses, marker printing, and confirming inactive stubs have no behavioral impact.
