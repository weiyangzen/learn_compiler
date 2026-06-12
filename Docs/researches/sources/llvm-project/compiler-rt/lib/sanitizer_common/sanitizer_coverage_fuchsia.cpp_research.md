# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_coverage_fuchsia.cpp

## Purpose
This Fuchsia-specific source implements sanitizer coverage trace-pc-guard collection using a single Zircon VMO rather than per-module `.sancov` files.

## Important APIs/data structures
`TracePcGuardController` owns coverage setup, guard initialization, trace recording, VMO sizing, and dump publication. Important state includes `setup_lock_`, mapped `array_`, `next_index_`, `vmo_`, and `vmo_name_`. Exports include `InitializeCoverage`, `__sanitizer_cov_trace_pc_guard`, `__sanitizer_cov_trace_pc_guard_init`, `__sanitizer_dump_trace_pc_guard_coverage`, and `__sanitizer_cov_dump`.

## Control flow
Guard constructors call `InitTracePcGuard`, which calls `Setup` before assigning guard indices. `Setup` creates a resizable VMO, names it, maps a large fixed virtual range, writes the sancov magic, and later resizes the VMO for more guards. Runtime trace calls atomically exchange a guard to zero and store the PC once. Dump publishes the VMO to Fuchsia sanitizer data services and logs a symbolizer-markup dumpfile message.

## Dependencies
The file is guarded by `SANITIZER_FUCHSIA` and depends on Zircon process, sanitizer, and syscall headers, sanitizer atomics, common flags, internal definitions, symbolizer markup constants, `Atexit`, and die callbacks.

## Integration points
Fuchsia sanitizer runtimes call `InitializeCoverage`; compiler-inserted coverage constructors and callbacks call the exported `__sanitizer_cov_*` functions. Offline tooling later consumes the published VMO.

## Risks
The implementation maps a very large virtual address range and relies on Fuchsia LP64. Coverage output is unsorted and unpruned by design. `__sanitizer_dump_coverage` is unimplemented on Fuchsia, so callers must use trace-pc-guard dumping. VMO handle ownership is consumed by publication.

## Test/build signals
Signals include Fuchsia compiler-rt builds, trace-pc-guard runtime tests, VMO publication tests, coverage dump marker output, and multi-threaded or `dlopen` constructor tests around guard initialization.
