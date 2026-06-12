# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_loongarch64.inc.S

## Purpose
This file implements the Linux LoongArch64 `vfork` interceptor stub, preserving the return address in out-of-band storage and calling the common parent-side cleanup hook.

## Important APIs/Data Structures
It uses `COMMON_INTERCEPTOR_SPILL_AREA`, the hidden real target `_ZN14__interception10real_vforkE`, and `COMMON_INTERCEPTOR_HANDLE_VFORK`. Register handling centers on `$ra`, `$sp`, and `$a0`.

## Control Flow
The wrapper allocates a small temporary frame, saves `$ra`, stores it in the spill area, and calls the real `vfork` through `la.local`/`jirl`. After the call it saves the return value, branches around the handler for the child (`$a0 == 0`), and in the parent passes the pre-call stack pointer to `COMMON_INTERCEPTOR_HANDLE_VFORK`. The exit path reloads `$ra`, restores `$a0`, and jumps back through `$ra`.

## Dependencies
The file depends on Linux LoongArch64, `sanitizer_asm.h`, and the interception symbol macros used elsewhere in the `vfork` family.

## Integration Points
It is one architecture specialization in the shared sanitizer `vfork` interception design. The runtime expects the same common spill-area and parent-handler contracts as on other architectures.

## Risks
Because the file hand-codes LoongArch calling conventions and uses a frame only for transient register movement, even small changes in assembler syntax or ABI assumptions could break `vfork` return semantics. The correctness boundary is especially tight around the saved `$ra` and reconstructed parent stack pointer.

## Test/Build Signals
It compiles only for `__loongarch_lp64` on Linux and exposes the standard wrapper/trampoline aliases. There are no embedded runtime assertions.
