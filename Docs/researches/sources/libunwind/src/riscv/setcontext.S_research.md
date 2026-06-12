# Research: sources/libunwind/src/riscv/setcontext.S

## Purpose
Restores a saved RISC-V execution context from the backend’s expected `ucontext` layout. It is the low-level counterpart to `getcontext.S` and underpins local resume.

## Important APIs/Data Structures
Main symbol is `_Uriscv_setcontext`. Important layout helpers come from `offsets.h` and `asm.h`.

## Control Flow
Linear assembly path: restore FP status/control and preserved FP regs when available, load the saved PC into a temporary, restore integer preserved and argument registers from the context record, reload saved `a0`, and jump to the saved PC with `jr`.

## Dependencies
Depends on `offsets.h`, `asm.h`, and agreement with the save-side context layout.

## Integration Points
Used directly by local RISC-V resume logic and any other path that resumes from a saved context record.

## Risks
Main risk is save/restore layout mismatch between assembly and C-side expectations.

## Test/Build Signals
Build signal is successful assembly under the active ABI macros. Runtime signal is correct round-trip restore of saved register state and control flow.
