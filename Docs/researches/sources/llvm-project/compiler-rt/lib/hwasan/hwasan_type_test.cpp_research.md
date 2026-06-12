# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_type_test.cpp

## Purpose

`hwasan_type_test.cpp` is a compile-time type-size test for HWASan internal interceptor definitions. It ensures internal jmp buffer representations are no larger than the platform types they mirror.

## Important APIs and Data Structures

The file uses `CHECK_TYPE_SIZE_FITS(TYPE)`, which expands to a `COMPILER_CHECK` comparing `sizeof(__hw_##TYPE)` with `sizeof(TYPE)`. Under `HWASAN_WITH_INTERCEPTORS`, it checks `jmp_buf` and `sigjmp_buf`.

## Control Flow

There is no runtime control flow. The translation unit includes HWASan and interception headers, then emits compile-time assertions only when interceptor support is enabled.

## Dependencies

The test depends on `interception/interception.h`, POSIX platform limit definitions, `hwasan.h`, `<setjmp.h>`, and sanitizer compile-time assertion machinery.

## Integration Points

The x86_64 setjmp assembly and HWASan interceptors rely on internal buffer definitions fitting the public libc buffers. This file participates in compiler-rt build validation to catch platform type drift early.

## Risks

If internal `__hw_jmp_buf` or `__hw_sigjmp_buf` layouts become too large, assembly wrappers could overwrite memory. The test checks size fit, not exact field semantics or alignment behavior.

## Test/Build Signals

The signal is successful compilation of the HWASan type-test object. A failed `COMPILER_CHECK` indicates an ABI mismatch between HWASan interceptor definitions and platform setjmp types.
