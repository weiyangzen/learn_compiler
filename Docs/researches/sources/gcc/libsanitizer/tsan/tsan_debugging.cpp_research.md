# Research: sources/gcc/libsanitizer/tsan/tsan_debugging.cpp

## Purpose
Implements TSan’s debugger-facing inspection API for the current report, report components, address classification, and allocation-stack lookup.

## Important APIs/Data Structures
- Report description helpers: `ReportTypeDescription`, `ReportLocationTypeDescription`, `CopyTrace`.
- Exported interfaces such as `__tsan_get_current_report`, `__tsan_get_report_data`, `__tsan_get_report_stack`, `__tsan_get_report_mop`, `__tsan_get_report_loc`, `__tsan_get_report_thread`, `__tsan_locate_address`, `__tsan_get_alloc_stack`.
- Runtime data structures accessed here: `ReportDesc`, `ReportStack`, `ReportMop`, `ReportLocation`, `ReportMutex`, `ReportThread`, `MBlock`, `ThreadContext`.

## Control Flow
Most functions are structured accessors: they read the current or supplied `ReportDesc`, bounds-check the requested index, copy selected fields into debugger buffers, and linearize symbolized stack frames into raw PC arrays. `__tsan_locate_address` classifies an arbitrary address as shadow, meta shadow, heap, stack, TLS, or global by consulting allocator ownership, thread registry state, and the symbolizer. `__tsan_get_alloc_stack` resolves heap metadata back to allocator and thread information, then returns the saved allocation stack.

## Dependencies
Depends on TSan runtime state (`tsan_rtl.h`), report structures, the public TSan interface declarations, allocator metadata, thread registry, symbolizer access, and stack depot lookup.

## Integration Points
Intended for debuggers or advanced diagnostics tooling inspecting a paused TSan process. It bridges internal report structures to stable C-callable interfaces.

## Risks
Some queries assume a stopped-world or debugger context and intentionally avoid locking or take coarse locks, so calling them in a fully live concurrent process may be unsafe or distort performance. They also expose internal structure counts and semantics closely tied to `ReportDesc`.

## Test/Build Signals
Built as part of `libtsan.la`. Signals include successful export of the debugging API and tests or debugger integrations that query report contents, address location, and allocation stacks without crashing or returning inconsistent counts.
