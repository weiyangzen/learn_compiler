# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/split-machine-functions.ll

## Purpose
LLVM IR fixture with profile metadata for split-machine-function unwind tests.

## Important APIs/Data Structures
Defines global `@k`, functions `_Z3bazv`, `_Z3barv`, `_Z3foov`, and `main`, plus instrumentation profile summary metadata and branch weights.

## Control Flow
`main` calls `foo`; `foo` loads `k` and branches to `baz` or `bar`, creating a shape suitable for compiler splitting under parent flags.

## Dependencies
Depends on LLVM IR tooling and parent compilation options that consume profile metadata for split machine functions.

## Integration Points
Supplies deterministic IR/profile metadata for LLDB tests that inspect unwind and symbol behavior after machine-function splitting.

## Risks
Profile metadata and branch structure are the contract. Optimizer or IR syntax changes can alter splitting decisions.

## Test/Build Signals
No local RUN lines; parent tests compile the IR and validate the resulting binary/unwind behavior.
