# Research: sources/llvm-project/bolt/test/Inputs/icf_main.c

## Purpose
- Test identical code folding handling. include <stdio.h>
- In this subset it represents `shared BOLT test inputs` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: foo, bar, main.
- Includes: #include <stdio.h>.

## Control Flow
- Runtime flow is contained in foo, bar, main; the file relies on callers/tests to invoke those functions and observe their symbols or behavior.

## Dependencies
- Source include dependencies: #include <stdio.h>.

## Integration Points
- Belongs to shared BOLT test inputs.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 14 lines, 146 bytes.
- No local CHECK directives were found.
