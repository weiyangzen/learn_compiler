# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-expression-fuzzer/lldb-expression-fuzzer.cpp

## Purpose
Implements a libprotobuf-mutator harness that converts generated C-like functions into expressions evaluated by LLDB against a real target process.

## Important APIs/Data Structures
Important APIs are `DEFINE_BINARY_PROTO_FUZZER`, `clang_fuzzer::Function`, `FunctionToString`, `SBDebugger`, `SBTarget`, `SBBreakpoint`, `SBLaunchInfo`, `SBProcess`, `SBValue`, `SBError`, `llvm::sys::fs::exists`, and `WithColor` reporting.

## Control Flow
Initialization ignores SIGPIPE on non-Windows, parses `--lldb_fuzzer_target=...`, falls back to `LLDB_FUZZER_TARGET`, validates the target exists, and initializes LLDB. Each protobuf input is converted to a C expression string, a debugger/target are created, a breakpoint on `main` is set, the target launches, `EvaluateExpression` runs on the generated expression, and debugger/module state is cleaned up.

## Dependencies
Depends on LLDB SB API, Clang protobuf fuzzer libraries, protobuf-mutator runtime, and an existing executable target supplied by env or command line.

## Integration Points
This harness exercises public expression evaluation in a realistic stopped process context, linking Clang-generated source expressions to LLDB target execution.

## Risks
Failures to create debugger/target/breakpoint/process are treated as fatal harness errors rather than skipped inputs, so environment issues can look like fuzzer crashes. Launching a process each iteration is expensive and can leak platform-specific state if cleanup is incomplete.

## Test/Build Signals
Build signal is `lldb-expression-fuzzer`. Runtime signals include startup validation of `LLDB_FUZZER_TARGET`, libFuzzer/protobuf-mutator execution, and artifacts with prefix `expression-`.
