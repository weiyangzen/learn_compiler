# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_setjmp_riscv64.S

## Purpose
This assembly file implements RISC-V64 setjmp/sigsetjmp interceptors for HWASan. It saves a predictable register buffer for the HWASan longjmp interceptor and stack tag cleanup path.

## Important APIs/Data Structures
It defines wrapper functions for `setjmp` and `sigsetjmp`, interceptor trampolines, and aliases for `__sigsetjmp` and `_setjmp`. The buffer layout stores `ra`, `s0` through `s11`, `sp`, and optionally floating-point saved registers depending on the RISC-V float ABI.

## Control Flow
`setjmp` places zero in `x11` for the savemask argument and tail-calls `sigsetjmp`. `sigsetjmp` stores saved registers into the buffer pointed to by `x10`, then tail-calls `__sigjmp_save`.

## Dependencies
The file depends on sanitizer assembly macros, builtins assembly helpers, sanitizer platform macros, `HWASAN_WITH_INTERCEPTORS`, RISC-V64 architecture macros, and `__sigjmp_save` from the interceptor implementation.

## Integration Points
`CMakeLists.txt` adds this file for `riscv64` builds. It must match `kHwRegisterBufSize` in `hwasan.h` and RISC-V restore logic in `hwasan_interceptors.cpp`.

## Risks
Float ABI conditionals must match the target ABI; unsupported float configurations trigger a build error. Register order and stack pointer offset must remain synchronized with the longjmp restore assembly.

## Test/Build Signals
RISC-V64 HWASan builds validate assembly and ABI conditionals. setjmp/longjmp runtime tests validate restoration and stack tag cleanup.
