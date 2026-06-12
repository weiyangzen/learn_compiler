# Research: sources/llvm-project/bolt/test/Inputs/indirect_goto.c

## Purpose
- Small C/C++ fixture used by BOLT tests to produce predictable functions, symbols, calls, or data layouts.
- In this subset it represents `shared BOLT test inputs` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: main.
- Assembly labels/symbols: L0, L1, L2, L3.

## Control Flow
- Runtime flow is contained in main; the file relies on callers/tests to invoke those functions and observe their symbols or behavior.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to shared BOLT test inputs.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 18 lines, 244 bytes.
- No local CHECK directives were found.
