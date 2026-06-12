# Research: sources/llvm-project/bolt/test/X86/Inputs/asm_main.c

## Purpose
- Small C/C++ fixture used by BOLT tests to produce predictable functions, symbols, calls, or data layouts.
- In this subset it represents `X86 BOLT test input coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: foo, main.

## Control Flow
- Runtime flow is contained in foo, main; the file relies on callers/tests to invoke those functions and observe their symbols or behavior.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to X86 BOLT test input coverage.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 6 lines, 53 bytes.
- No local CHECK directives were found.
