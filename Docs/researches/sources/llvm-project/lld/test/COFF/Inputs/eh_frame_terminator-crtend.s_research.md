# Research: sources/llvm-project/lld/test/COFF/Inputs/eh_frame_terminator-crtend.s

## Purpose
Provides a minimal `.eh_frame` terminator-like section labeled `__FRAME_END__`.

## Important APIs/Data Structures
Defines `.section .eh_frame,"dr"`, label `__FRAME_END__`, and one byte value `3`.

## Control Flow
Assembler emits a COFF object whose `.eh_frame` contribution can be ordered or recognized as a terminator in linker tests.

## Dependencies
Depends on COFF assembly section syntax.

## Integration Points
Used by tests around `.eh_frame` merging and crtend terminator placement.

## Risks
The special label name is the important integration point; renaming it removes intended crtend behavior.

## Test/Build Signals
Signals are assembly success and final `.eh_frame` content/order checks.
