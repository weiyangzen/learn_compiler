# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_setjmp_aarch64.S

## Purpose
This assembly file implements AArch64 setjmp/sigsetjmp interceptors for HWASan. It saves a known register layout that the C++ longjmp interceptor can later restore while clearing stack tags.

## Important APIs/Data Structures
It defines wrappers for `setjmp`, `sigsetjmp`, Android `setjmp_bionic`, interceptor trampolines, and aliases for `_setjmp` and `__sigsetjmp` depending on platform. The saved layout corresponds to `__hw_register_buf` in `hwasan.h`.

## Control Flow
`setjmp` sets the signal-mask argument to zero and branches to `sigsetjmp`; Android's bionic variant sets it to one. `sigsetjmp` stores callee-saved general and floating registers plus stack pointer into the buffer, then branches to `__sigjmp_save`.

## Dependencies
The file depends on sanitizer assembly macros, builtins assembly helpers, sanitizer platform macros, `HWASAN_WITH_INTERCEPTORS`, and AArch64 assembly conventions. It also relies on `__sigjmp_save` from `hwasan_interceptors.cpp`.

## Integration Points
It is selected by `CMakeLists.txt` for AArch64 architectures. It works with `InternalLongjmp` in `hwasan_interceptors.cpp` and the HWASan jmp-buffer layout in `hwasan.h`.

## Risks
Register order and buffer offsets must match the C++ restore path exactly. The function must not modify link register or stack pointer before saving context. Android aliases differ from non-Android aliases.

## Test/Build Signals
AArch64 interceptor builds and setjmp/longjmp runtime tests validate this file. Assembly directives should also preserve non-executable stack and GNU branch-protection metadata.
