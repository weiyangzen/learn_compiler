# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/trap_frame_sym_ctx.s

## Purpose
Assembly fixture for symbol-context and unwinding behavior through a signal/trap-frame-like trampoline.

## Important APIs/Data Structures
Defines `bar`, `asm_main`, and `tramp`; `tramp` is marked with `.cfi_signal_frame` and CFI that matches the caller frame.

## Control Flow
`asm_main` pushes `tramp` as a return address and jumps to `bar`; returning reaches the trampoline, whose CFI models signal-frame cleanup.

## Dependencies
Depends on x86_64 assembler CFI support, especially `.cfi_signal_frame`, and parent LLDB unwind tests.

## Integration Points
Exercises LLDB symbol context and unwind handling for trap/signal trampoline frames.

## Risks
Signal-frame CFI can change how LLDB classifies frames and chooses symbol contexts. Incorrect handling may attribute frames to the wrong function.

## Test/Build Signals
No local RUN lines; parent checks validate symbol context around the trampoline.
