# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_flags.inc

## Purpose
Defines the MemProf-specific runtime options through `MEMPROF_FLAG` macro invocations. It is the single source for flag names, types, defaults, and descriptions.

## Important APIs/Data Structures
Important flags include controls for dumping at exit, text versus raw profile output, terse printing, atexit stats, shadow-gap protection, and shadow unmapping behavior. The exact fields become members of `Flags`.

## Control Flow
There is no direct runtime control flow; including files expand the macro list into structure fields, default assignments, and parser registration. Runtime branches then consume those fields.

## Dependencies
Depends on an including context that defines `MEMPROF_FLAG`. It has no independent include guard by design.

## Integration Points
Integrates with `MEMPROF_OPTIONS`, `__memprof_default_options_str`, `memprof_rtl.cpp`, allocator profile dumping, stats printing, and shadow setup.

## Risks
Risks include incorrect defaults altering profile output or memory protection, stale descriptions, and options that are parsed but not tested by runtime behavior.

## Test/Build Signals
Build signals are successful repeated inclusion from `memprof_flags.h` and `memprof_flags.cpp`. Tests should parse each flag and verify visible behavior such as text output, dump-at-exit, and shadow-gap protection.

## Additional Notes
Additional notes: The file contains a guard that errors if `MEMPROF_FLAG` is not defined, preventing accidental direct inclusion. The options cover memory layout cleanup (`unmap_shadow_on_exit`, `protect_shadow_gap`), diagnostic verbosity (`print_legend`, `print_full_thread_history`), allocator semantics (`allocator_frees_and_returns_null_on_realloc_zero`), and output mode (`print_text`, `print_terse`, `dump_at_exit`).
