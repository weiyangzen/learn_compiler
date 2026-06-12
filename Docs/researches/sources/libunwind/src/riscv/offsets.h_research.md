# Research: sources/libunwind/src/riscv/offsets.h

## Purpose
Defines the byte offset from a Linux RISC-V `ucontext_t` base to the embedded machine-context register block. It keeps assembly and C signal-frame code aligned on one symbolic constant.

## Important APIs/Data Structures
The only important definition in this subset is `UC_MCONTEXT_REGS_OFF`, set to `176` for Linux and documented against the upstream kernel `ucontext` layout.

## Control Flow
Pure preprocessor control flow: Linux gets the definition; other OSes fail with `#error`.

## Dependencies
Depends semantically on Linux’s `ucontext` layout and textually on nothing else.

## Integration Points
Shared dependency of `getcontext.S`, `setcontext.S`, and signal-frame code in `Gstep.c`.

## Risks
Main risk is layout drift if Linux changes the offset and the literal is not updated.

## Test/Build Signals
Build signal is explicit unsupported-OS failure. Runtime signal is correct context save/restore and signal-frame reconstruction.
