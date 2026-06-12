# Research: sources/linux/include/trace/events/mmap.h

## Purpose
`mmap.h` defines mmap subsystem tracepoints for unmapped-area search results and exit_mmap teardown.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mmap`.
- Trace events: `vm_unmapped_area`, `exit_mmap`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `vm_unmapped_area` records selected address, total VM, flags, length, low/high limits, alignment mask/offset; `exit_mmap` records mm and maple tree pointers.

## Control flow
MM code emits unmapped-area traces when choosing a VMA hole and exit_mmap when tearing down a process address space.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads are supplied by mmap layout and mm teardown code.

## Integration points
Helps debug address-space layout decisions and process memory teardown, especially with maple-tree VMA management.

## Risks
Address values may be sensitive and affected by pointer/address restrictions; single events need process context from surrounding traces.

## Test/build signals
Build validates mmap tracepoint call sites; runtime signal is `events/mmap/*` during mmap/brk/munmap and process exit.
