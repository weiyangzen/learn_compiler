# Research: sources/llvm-project/flang/unittests/Frontend/FrontendActionTest.cpp

## Purpose
This GoogleTest file exercises frontend action execution over temporary Fortran inputs and outputs. It covers preprocessing, syntax-only parsing, LLVM IR emission, and assembly emission action paths.

## Important APIs/Data Structures
- `FrontendActionTest` is a fixture that owns temporary input/output setup.
- `CompilerInstance`, `CompilerInvocation`, and `FrontendOptions` configure action execution.
- `executeCompilerInvocation()` from `flang/FrontendTool/Utils.h` drives the frontend.
- LLVM target initialization, host triple utilities, and filesystem/raw stream APIs support code-generation actions.

## Control Flow
The fixture writes source text to temporary files and configures invocation arguments. Individual tests run an action, then read generated output or inspect success state. `TestInputOutput` validates file setup, `PrintPreprocessedInput` checks preprocessing, `ParseSyntaxOnly` checks parse-only execution, and the codegen tests initialize targets before emitting LLVM IR or assembly.

## Dependencies
The file depends on Flang frontend/tool headers, LLVM filesystem, target selection, host triple, raw streams, and GoogleTest.

## Integration Points
These tests cover the same high-level frontend action dispatch used by the Flang driver. They connect option parsing, file handling, parser/semantics, lowering, and LLVM backend setup.

## Risks
Temporary file cleanup and host target availability can affect portability. Output expectations may be sensitive to backend target changes or action output formatting.

## Test/Build Signals
Passing tests in `FlangFrontendTests` signal that frontend actions can be invoked programmatically and produce expected output files for core compilation modes.
