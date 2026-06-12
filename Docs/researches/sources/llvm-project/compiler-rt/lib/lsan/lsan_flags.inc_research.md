# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_flags.inc

## Purpose
Defines the LSan-specific runtime flag inventory through `LSAN_FLAG` macro invocations. This file is included by both the flag structure declaration and the default/registration code.

## Important APIs/Data Structures
Important flags include `use_globals`, `use_stacks`, `use_registers`, `use_tls`, `use_root_regions`, `use_ld_allocations`, `use_unaligned`, `use_poisoned`, `log_pointers`, `log_threads`, `report_objects`, `resolution`, `max_leaks`, `suppressions`, `print_suppressions`, `thread_suspend_fail`, `tries`, and `use_detached`.

## Control Flow
The control flow is macro-driven: `Flags` expands fields from this file, `Flags::SetDefaults` assigns defaults, and `RegisterLsanFlags` publishes each option to sanitizer_common's flag parser. Runtime code branches on these fields while building roots, scanning memory, applying suppressions, and printing reports.

## Dependencies
Depends on the `LSAN_FLAG(Type, Name, DefaultValue, Description)` macro supplied by the including file. It has no standalone include guard because it is intended for repeated macro expansion.

## Integration Points
Integrates with `LSAN_OPTIONS`, `__lsan_default_options`, common sanitizer options, and every scanner path in `lsan_common.cpp`. It is the main configuration contract for tests and users tuning leak detection precision versus performance.

## Risks
Risks include defaults that change detector semantics globally, descriptions drifting from behavior, and flags such as `use_unaligned` or `use_poisoned` materially changing false-positive and false-negative rates. `thread_suspend_fail` is especially sensitive because it controls fatal versus permissive behavior.

## Test/Build Signals
Build signals are successful macro inclusion from `lsan_common.h` and `lsan_common.cpp`. Tests should parse each flag from `LSAN_OPTIONS` and verify important combinations such as globals disabled, root regions disabled, max leak limiting, object reporting, and multiple tries.

