# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_flags.h

## Purpose
Declares MemProf runtime flags and accessors. It turns `memprof_flags.inc` entries into fields of `__memprof::Flags`.

## Important APIs/Data Structures
Important declarations include `struct Flags`, `Flags::SetDefaults`, `extern Flags memprof_flags_dont_use_directly`, inline `flags()`, and `InitializeFlags`.

## Control Flow
Control flow is macro-based: the header creates the data layout, `memprof_flags.cpp` fills defaults and parser bindings, and runtime code reads `flags()` after initialization.

## Dependencies
Depends on sanitizer internal definitions and `memprof_flags.inc`. It is included by most MemProf runtime sources that branch on configuration.

## Integration Points
Integrates with allocator dumping, shadow setup, initialization, stack behavior, and stats printing through shared runtime configuration.

## Risks
Risks include adding a flag without updating defaults or tests, field layout assumptions across object files, and direct use of the global instead of `flags()`.

## Test/Build Signals
Build signals are consistent macro expansion in declaration and implementation. Tests should verify every flag can be parsed and that default values match the intended runtime behavior.

## Additional Notes
Additional notes: The comment documents all supported override layers, which matters because MemProf has both runtime-library defaults and binary-provided defaults. The header also intentionally names the global `memprof_flags_dont_use_directly` to steer code through the inline `flags()` accessor.
