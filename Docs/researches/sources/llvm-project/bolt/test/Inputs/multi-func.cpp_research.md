# Research: sources/llvm-project/bolt/test/Inputs/multi-func.cpp

## Purpose
- include <iostream> Multiple functions to test selective dumping
- In this subset it represents `shared BOLT test inputs` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: add, multiply, main_helper, main_secondary, other_function, main.
- Includes: #include <iostream>.

## Control Flow
- Runtime flow is contained in add, multiply, main_helper, main_secondary, other_function, main; the file relies on callers/tests to invoke those functions and observe their symbols or behavior.

## Dependencies
- Source include dependencies: #include <iostream>.

## Integration Points
- Belongs to shared BOLT test inputs.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 24 lines, 503 bytes.
- No local CHECK directives were found.
