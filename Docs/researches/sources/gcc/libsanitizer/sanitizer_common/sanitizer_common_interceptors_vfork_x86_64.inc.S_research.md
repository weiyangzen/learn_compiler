# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_x86_64.inc.S

## Purpose
This file is the Linux x86_64 `vfork` interceptor wrapper. It uses a minimal hand-written prologue so sanitizer state survives the double-return semantics of `vfork`.

## Important APIs/Data Structures
It centers on `COMMON_INTERCEPTOR_SPILL_AREA`, `COMMON_INTERCEPTOR_HANDLE_VFORK@PLT`, and the RIP-relative `real_vfork` pointer. Like the i386 variant, it emits `_CET_ENDBR` for CET-friendly entry.

## Control Flow
The wrapper saves `rcx`, asks the spill-area helper for a storage slot, pops the original return address into `rdi`, and writes it to the spill area before calling the real `vfork`. On return it restores the original return address into the synthetic stack frame, calls the parent handler only when `rax != 0`, then pops the saved result and returns.

## Dependencies
It depends on Linux x86_64, `sanitizer_asm.h`, ELF PLT/RIP-relative addressing, and the interception trampoline macros.

## Integration Points
This is the 64-bit x86 implementation of the common sanitizer `vfork` design. The parent handler sees the pre-call stack pointer layout arranged by this stub and clears any shadow-stack metadata that would otherwise be inherited.

## Risks
The code is intentionally tiny but very fragile: it assumes exact stack contents, CET-compatible control flow, and correct parent/child branching. Any change to calling convention, red-zone assumptions, or saved register use can turn into silent corruption.

## Test/Build Signals
It is compiled only for `__x86_64__` on Linux. The wrapper symbol, trampoline alias, and clean CET-enabled assembly are the main build signals.
