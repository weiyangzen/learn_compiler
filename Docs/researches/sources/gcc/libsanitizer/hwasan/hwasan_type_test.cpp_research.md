# Research: sources/gcc/libsanitizer/hwasan/hwasan_type_test.cpp

## Purpose
Acts as a compile-time ABI guard for HWASan's internal `setjmp`/`sigsetjmp` shadow types, ensuring the runtime's internal save-buffer representations fit within the platform libc types they are meant to intercept.

## Important APIs/data structures
Defines a single macro, `CHECK_TYPE_SIZE_FITS(TYPE)`, which expands to `COMPILER_CHECK(sizeof(__hw_TYPE) <= sizeof(TYPE))`. Under `HWASAN_WITH_INTERCEPTORS`, it applies this to `jmp_buf` and `sigjmp_buf`.

## Control flow
There is no runtime control flow. The translation unit succeeds only if the compiler can validate the size relationships at compile time. Failure prevents the HWASan runtime from building with an incompatible internal buffer layout.

## Dependencies
Depends on `interception/interception.h`, `sanitizer_platform_limits_posix.h`, `hwasan.h`, and `<setjmp.h>`. The internal `__hw_jmp_buf` and `__hw_sigjmp_buf` type names are expected to come from the HWASan/interception side of the runtime.

## Integration points
This file is tightly connected to the architecture-specific `hwasan_setjmp_*.S` interceptors and the higher-level longjmp handling APIs. It is a safeguard that those assembly wrappers are not writing beyond the bounds of the platform's jump-buffer storage.

## Risks
The check only validates size, not exact field order or alignment, so ABI mismatches can still exist even when the file compiles. It is also gated by `HWASAN_WITH_INTERCEPTORS`, meaning builds without interceptors skip the protection entirely.

## Test/build signals
The file itself is the build signal: compilation failure means an ABI drift between HWASan's internal jump-buffer view and the target libc types. There are no runtime tests or code paths.
