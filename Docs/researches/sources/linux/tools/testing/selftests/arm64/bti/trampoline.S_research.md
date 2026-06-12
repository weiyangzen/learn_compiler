# Research: sources/linux/tools/testing/selftests/arm64/bti/trampoline.S

## Purpose
This assembly file defines the indirect branch trampolines used to enter BTI target stubs in different ways.

## Important APIs/Data Structures
It exports `call_using_br_x0`, `call_using_br_x16`, and `call_using_blr`, with BTI/PAC helper macros from `assembler.h`.

## Control Flow
`call_using_br_x0()` branches directly through `x0`. `call_using_br_x16()` moves the target to `x16` and branches. `call_using_blr()` signs the frame, calls through `blr x0`, restores the frame, authenticates, and returns.

## Dependencies
It depends on arm64 branch semantics and `assembler.h` macros.

## Integration Points
`test.c` uses these trampolines to test expected compatibility between branch type and target BTI landing pad.

## Risks
Changing the trampoline instructions changes the generated BTYPE state and therefore the expected SIGILL matrix.

## Test/Build Signals
Incorrect trampoline behavior appears as TAP failures for the corresponding `call_using_*` test names.
