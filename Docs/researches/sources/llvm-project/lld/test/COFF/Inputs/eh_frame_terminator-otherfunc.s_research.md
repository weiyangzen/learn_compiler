# Research: sources/llvm-project/lld/test/COFF/Inputs/eh_frame_terminator-otherfunc.s

## Purpose
Provides a normal function plus a non-terminator `.eh_frame` contribution for ordering tests.

## Important APIs/Data Structures
Defines global `otherfunc` returning with `ret`, then `.eh_frame,"dr"` containing byte `2`.

## Control Flow
Assembler emits code and unwind-frame bytes; linker tests combine it with a crtend fixture to check terminator placement.

## Dependencies
Depends on COFF assembly syntax and `.eh_frame` section handling.

## Integration Points
Integrated into `.eh_frame` ordering tests with `eh_frame_terminator-crtend.s`.

## Risks
Changing the `.eh_frame` byte or symbol name can invalidate expected section contents. This fixture intentionally lacks `__FRAME_END__`.

## Test/Build Signals
Signals include assembly and linked `.eh_frame` inspection.
