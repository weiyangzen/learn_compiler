# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_aarch64.S

## Purpose
This assembly file implements AArch64 setjmp-family interceptors that notify TSan about saved stack state before tail-calling the real libc routines.

## Important APIs/data structures
- Interceptors are emitted for `setjmp`, `_setjmp`, `sigsetjmp`, and, on non-Apple targets, `__sigsetjmp`.
- Each wrapper calls the hidden C++ helper `__tsan_setjmp` with the caller stack pointer.
- GOT-backed symbols such as `_ZN14__interception11real_setjmpE` hold the real libc entry points used for the final tail branch.
- The file uses CFI directives, BTI annotations, and `GNU_PROPERTY_BTI_PAC_GCS` to keep unwinding and branch protection metadata correct.

## Control flow
Each interceptor saves frame/link state, stores the original arguments, computes the pre-wrapper stack pointer, and calls `__tsan_setjmp`. It then restores the original arguments and frame state and branches directly to the real libc implementation. `sigsetjmp` variants preserve both the jump-buffer and `savesigs` arguments across the instrumentation call.

## Dependencies
The file depends on sanitizer assembly macros from `sanitizer_asm.h`, AArch64 helper definitions from `builtins/assembly.h`, and the interception layer's real-function pointers.

## Integration points
The C++ side of the handshake is implemented in the runtime, which records stack state for later `longjmp` handling. `tsan_platform_linux.cpp` and `tsan_platform_mac.cpp` provide the platform-specific logic for recovering stack pointers from `jmp_buf` contents after the real libc routine runs.

## Risks
This code sits directly on ABI boundaries. Incorrect stack-pointer calculation, missed argument preservation, or wrong real-function symbol resolution would break setjmp semantics or corrupt TSan's shadow-stack bookkeeping. Apple and non-Apple symbol naming differences make this especially sensitive to platform-specific linker conventions.

## Test/build signals
The entire file is guarded by `#if defined(__aarch64__)`. The presence of BTI/CFI metadata and Apple-vs-non-Apple real-symbol logic is a strong signal that both assembler support and exact platform ABI matching are required for successful builds.
