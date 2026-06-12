# Research: sources/llvm-project/bolt/test/Inputs/jump_table_icp.cpp

## Purpose
- include "stub.h"
- In this subset it represents `shared BOLT test inputs` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: inc, inc_dup, main.
- Includes: #include "stub.h".

## Control Flow
- Runtime flow is contained in inc, inc_dup, main; the file relies on callers/tests to invoke those functions and observe their symbols or behavior.

## Dependencies
- Source include dependencies: #include "stub.h".
- Depends on the local `stub.h` fixture contract for `puts`/`printf`-like declarations.

## Integration Points
- Belongs to shared BOLT test inputs.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 37 lines, 795 bytes.
- No local CHECK directives were found.
- Instruction mix signal: c (1).
