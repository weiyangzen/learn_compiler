# Research: sources/gcc/libsanitizer/tsan/tsan_interface_ann.h

## Purpose
This header exposes the minimal public annotation interface for acquire and release operations. It is the narrow declaration side for the annotation implementation in `tsan_interface_ann.cpp`.

## Important APIs/Data Structures
- `__tsan_acquire(void *addr)`
- `__tsan_release(void *addr)`
- Both are exported with `SANITIZER_INTERFACE_ATTRIBUTE` and C linkage.

## Control Flow
- The file contains declarations only. Callers include it to obtain the ABI for low-level happens-before annotations.

## Dependencies
- Only `sanitizer_internal_defs.h` is included, keeping the header small and C-compatible.

## Integration Points
- User code, tests, or adapter layers can include this header when they only need acquire/release annotations instead of the larger `tsan_interface.h`.
- The implementation lives in `tsan_interface.cpp`, so this header is part of that ABI boundary.

## Risks
- The surface is intentionally tiny, so accidental expansion or inclusion churn would weaken its role as a lightweight annotation header.
- If declarations drift from the implementation, callers will fail at link time rather than compile time.

## Test/Build Signals
- The file is stable ABI glue with no conditional compilation beyond C/C++ linkage; regressions here are mostly export or linkage regressions.

