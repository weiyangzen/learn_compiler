# Research: sources/gcc/libsanitizer/hwasan/hwasan_setjmp_aarch64.S

## Purpose
Provides AArch64 assembly interceptors for `setjmp` and `sigsetjmp` so HWASan can preserve an exact caller context without compiler-generated stack adjustments that would break longjmp-related shadow cleanup.

## Important APIs/data structures
Defines wrapped entry points for `setjmp`, optionally `setjmp_bionic`, and `sigsetjmp`, plus trampoline aliases produced by sanitizer assembly macros. The effective data structure is the target `jmp_buf` layout: the code stores callee-saved general registers, floating-point registers `d8-d15`, and the caller stack pointer into the buffer expected by the platform ABI.

## Control flow
`setjmp` sets the second argument to zero and branches to `sigsetjmp`; Android's `setjmp_bionic` sets it to one. `sigsetjmp` writes the preserved register state into the caller-supplied buffer, stores `sp`, and tail-transfers to `__sigjmp_save`, which is implemented in the interceptor layer. The routine never creates its own frame, satisfying the requirement that the saved context reflect the caller rather than the wrapper.

## Dependencies
Depends on `sanitizer_asm.h`, `builtins/assembly.h`, and `sanitizer_platform.h` macros. It is only built when `HWASAN_WITH_INTERCEPTORS` and `__aarch64__` are true. Android-specific aliasing is enabled behind `SANITIZER_ANDROID`.

## Integration points
This file is the architecture-specific half of HWASan's longjmp handling. The companion public API is `__hwasan_handle_longjmp` from `hwasan_interface.h`, while the assembly wrapper itself integrates with `hwasan_interceptors.cc` through `__sigjmp_save`. The type-size guard in `hwasan_type_test.cpp` exists partly to ensure the internal saved-buffer view fits the platform `jmp_buf`.

## Risks
Any mismatch with libc `jmp_buf` layout or register-save convention will silently corrupt non-local jump behavior. The file relies on exact no-frame behavior; compiler reimplementation in C would be unsafe. Android and non-Android alias rules differ, so build-time macro drift would change which symbols are intercepted.

## Test/build signals
Strong build signals are the architecture and interceptor guards, the generated trampoline aliases, and successful linkage against `__sigjmp_save`. There is no runtime self-test here; validation is indirect through working `setjmp`/`longjmp` interception and the compile-time type-fit checks in `hwasan_type_test.cpp`.
