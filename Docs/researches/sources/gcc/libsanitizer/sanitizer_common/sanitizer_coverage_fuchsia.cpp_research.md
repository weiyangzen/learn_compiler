# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_coverage_fuchsia.cpp

## Purpose
This file implements the Fuchsia-specific SanitizerCoverage runtime for trace-pc-guard instrumentation. Unlike the generic sancov path, it writes one unsplit coverage blob into a Zircon VMO and publishes that object to the system at process exit.

## Important APIs/Data Structures
`TracePcGuardController` is the central class. It owns `setup_lock_`, `array_`, `next_index_`, `vmo_`, and `vmo_name_`, and uses `MappingSize` to reserve a maximal virtual mapping. The exported entry points are `InitializeCoverage`, `__sanitizer_cov_trace_pc_guard`, `__sanitizer_cov_trace_pc_guard_init`, `__sanitizer_dump_trace_pc_guard_coverage`, and `__sanitizer_cov_dump`.

## Control Flow
Guard-array constructors call `InitTracePcGuard`, which lazily runs `Setup` and assigns monotonically increasing indices to each guard slot. During execution, `TracePcGuard` atomically exchanges a guard slot to zero and stores the PC exactly once into the shared array. At exit or on fatal termination, `Dump` publishes the VMO through `__sanitizer_publish_data` and logs symbolizer markup that points external tooling at the blob.

## Dependencies
The implementation is tightly bound to Zircon via VMO creation, mapping, property updates, and data publication syscalls. It also depends on common sanitizer flags, atomics, `Atexit`, die callbacks, and Fuchsia symbolizer markup constants.

## Integration Points
This is the Fuchsia replacement for the usual file-per-module coverage writer. Compiler-generated trace-pc-guard instrumentation calls its weak exported hooks directly, and sanitizer runtime init calls `InitializeCoverage` to register dump-on-exit behavior.

## Risks
The implementation assumes LP64 and reserves a very large virtual mapping (`sizeof(uptr) << 32`) to avoid remapping later. It also intentionally does not sort or prune zero PCs, so the output size is the worst-case full-coverage size. `__sanitizer_dump_coverage` is left unimplemented, reflecting that the generic sancov file writer does not apply on this platform.

## Test/Build Signals
The file is compiled only under `SANITIZER_FUCHSIA` and enforces that assumption with `static_assert(SANITIZER_WORDSIZE == 64)`. Successful build requires Zircon headers and the runtime wiring for exit/die callbacks.
