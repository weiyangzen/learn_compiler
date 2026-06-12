# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_interceptors_memintrinsics.h

## Purpose
Declares MemProf memory-intrinsic interceptor entry points. It provides the ABI used by instrumentation or runtime code to account for bulk memory reads and writes.

## Important APIs/Data Structures
Important declarations and macros include `DECLARE_REAL` entries for `memcpy` and `memset`, `ACCESS_MEMORY_RANGE`, `MEMPROF_READ_RANGE`, and `MEMPROF_WRITE_RANGE`. The exported `__memprof_memcpy`, `__memprof_memset`, and `__memprof_memmove` prototypes live in `memprof_interface_internal.h`, while this private header supplies the macro machinery used by their implementation.

## Control Flow
The header has no standalone algorithmic flow; the implementation expands these macros before calling the real or internal memory operation, causing source and destination ranges to be recorded in shadow memory without adding helper stack frames.

## Dependencies
Depends on interception support, MemProf internal/interface definitions, and `memprof_mapping.h` for access-recording declarations. It is paired with `memprof_interceptors_memintrinsics.cpp`.

## Integration Points
Integrates compiler instrumentation, libc memory operation wrappers, and the MemProf shadow mapping layer.

## Risks
Risks include macro misuse that creates extra stack frames, missing real-function declarations for libc variants, and ABI mismatch between exported memintrinsic symbols declared in `memprof_interface_internal.h` and the implementation that includes this header.

## Test/Build Signals
Build signals are successful linkage of instrumented code that references these intrinsic handlers. Tests should compile code that lowers to memory intrinsics and confirm the symbols resolve and record accesses.

