# Research: sources/gcc/libsanitizer/tsan/tsan_interface.h

## Purpose
This header defines the main public ThreadSanitizer instrumentation ABI. It is meant to be included by compiler-instrumented code, tests, and clients that call the runtime directly.

## Important APIs/Data Structures
- Process/runtime entry points: `__tsan_init`, `__tsan_default_options`, `__tsan_flush_memory`.
- Memory instrumentation hooks: `__tsan_read*`, `__tsan_write*`, unaligned variants, explicit-PC variants, and range access functions.
- Object/model hooks: `__tsan_vptr_read`, `__tsan_vptr_update`, `__tsan_memcpy`, `__tsan_memset`, `__tsan_memmove`, `__tsan_func_entry`, `__tsan_func_exit`.
- Thread/report hooks: ignore regions, idle notification, external tag APIs, and report-query APIs such as `__tsan_get_report_data`.
- Public atomic ABI types in namespace `__tsan`: `a8`, `a16`, `a32`, `a64`, optional `a128`, and memory-order enum `morder`.
- Full atomic ABI declarations, including C/C++ and Go-specific forms.

## Control Flow
- This file is declarative rather than executable: it establishes the symbol contract that compiler instrumentation and runtime implementation files must satisfy.
- The first section exposes C ABI hooks for memory accesses, reporting, and synchronization.
- The second section defines type aliases and enums used by the atomic ABI, then declares all atomic entry points.

## Dependencies
- Only `sanitizer_internal_defs.h` is included, which matches the comment that this header should stay dependency-light.
- The header imports `ThreadID` and `uptr` from sanitizer common code.

## Integration Points
- LLVM/GCC instrumentation inserts calls to these symbols into instrumented binaries.
- TSan tests include this header directly to exercise the ABI.
- Runtime implementation files such as `tsan_interface.cpp`, `tsan_interface.inc`, and `tsan_interface_atomic.cpp` must remain consistent with these declarations.
- External report consumers use the report-query and external-tag APIs defined here.

## Risks
- The file explicitly marks parts of the ABI as stable, including atomic type layout; incompatible edits would break instrumented binaries.
- It must not accumulate extra includes, because instrumented code depends on it being lightweight and C-compatible.
- The breadth of exported surface means stale declarations can silently diverge from implementation files.

## Test/Build Signals
- The comments state this header is used by instrumented programs and tests, so build breaks here likely cascade widely.
- Preprocessor guards such as `SANITIZER_GO` and `__TSAN_HAS_INT128` indicate the ABI shape varies by target and compiler support, which is a key portability signal.

