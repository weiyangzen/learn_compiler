# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/fdata-escape-chars-syms.txt

## Purpose
This symbol-rename map gives test symbols names containing whitespace and backslashes for fdata escaping coverage.

## Important APIs and Data Structures
The file maps generated symbols to `symb whitespace`, `symb backslash\`, and `static symb backslash\`.

## Control Flow
Parent tests pass it to `llvm-objcopy --redefine-syms` so later instrumentation and profile conversion must escape those names correctly.

## Dependencies
It depends on llvm-objcopy symbol redefinition syntax.

## Integration Points
It integrates with `fdata-escape-chars.ll` and `link_fdata.py` escaping behavior.

## Risks
Incorrect escaping here can make symbol names impossible to parse in fdata or FileCheck.

## Test/Build Signals
Signals are parent tests observing escaped symbol names in generated fdata and BOLT finalized output.
