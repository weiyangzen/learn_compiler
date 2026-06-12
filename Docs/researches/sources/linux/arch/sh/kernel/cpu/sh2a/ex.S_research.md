# Research: sources/linux/arch/sh/kernel/cpu/sh2a/ex.S

## Purpose
Provides SH-2A exception-vector or trap support assembly that connects hardware events to the C-side SH exception framework.

## Important APIs/Data Structures
- Assembly entry `ENTRY(vbr_base)`.
- Local control label `exception_entry0`.
- Local control label `exception_trampoline0`.
- Local control label `exception_entry1`.
- Local control label `exception_trampoline1`.

## Control Flow
The file is a short assembly control path around exception dispatch. It exists to meet the exact register-save and vectoring rules of the SH core before ordinary C code can safely run.

## Dependencies
- Includes <linux/linkage.h>
- Depends on generated offset headers and SH calling/stack conventions staying synchronized with the C structures they describe.

## Integration Points
- Exports the primary trap or exception entry symbols consumed by vector setup code.
- Uses C helpers declared in the included asm headers after the raw register save is complete.

## Risks
Assembly entry code is highly fragile: stack offsets, privilege-bit handling, and save/restore ordering must match the exact ABI and `pt_regs` expectations. Any mismatch corrupts debugging, signal delivery, or kernel re-entry.

## Test/Build Signals
- Build signal is successful assembly with generated offset headers in sync.
- Runtime signal is correct handling of syscalls, traps, and returns to user mode on the targeted SH core.
