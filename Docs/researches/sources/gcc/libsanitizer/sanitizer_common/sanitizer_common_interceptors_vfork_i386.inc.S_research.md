# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_i386.inc.S

## Purpose
This is the Linux i386 `vfork` interceptor stub. It handles the peculiarities of 32-bit x86 PIC code, stack teardown, and restoring the original return address after the real `vfork` returns.

## Important APIs/Data Structures
Key symbols are `COMMON_INTERCEPTOR_SPILL_AREA`, `COMMON_INTERCEPTOR_HANDLE_VFORK@PLT`, and the GOT-based `real_vfork` pointer. The wrapper also emits `_CET_ENDBR` for control-flow enforcement compatibility.

## Control Flow
The stub removes the return address from the normal frame, stores it through the spill area, builds the GOT base, and calls the real `vfork`. It then reconstructs a synthetic frame containing the saved return address, preserved `ebx`, and the `vfork` result. The parent path calls `COMMON_INTERCEPTOR_HANDLE_VFORK` with the original stack pointer, and the exit path restores `eax`, `ebx`, and returns through the restored address.

## Dependencies
It depends on Linux i386 assembly support in `sanitizer_asm.h`, ELF GOT relocation conventions, and the sanitizer interception trampoline macros.

## Integration Points
This object is the x86 32-bit assembly half of the common `vfork` interceptor. The runtime-side `COMMON_INTERCEPTOR_HANDLE_VFORK` logic relies on the stack pointer argument layout established here.

## Risks
The stub mixes CET, GOT math, manual frame reconstruction, and nonstandard use of the stack, so it is especially sensitive to toolchain and ABI drift. Incorrect handling of `ebx` or the stored return address would break PIC code or unwind through garbage.

## Test/Build Signals
Compilation is restricted to `__i386__` on Linux. Successful link of the wrapper symbol and PLT references is the main build-time signal.
