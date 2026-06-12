# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/EvaluateRequestHandler.cpp

## Purpose
Implements DAP `evaluate` for REPL commands, variable paths, expressions, hovers, memory references, and value/declaration locations.

## Important APIs/data structures
Uses `EvaluateArguments`, `EvaluateResponseBody`, `EvaluateContext`, `ReplMode`, `SBFrame`, `SBValue`, `VariableDescription`, variable reference storage, and encoded memory/location references.

## Control flow
Trims the expression, decides whether to run it as an LLDB command, rejects expression evaluation while running, repeats the last REPL variable expression when empty, prefers `GetValueForVariablePath`, falls back to expression evaluation, persists REPL values, formats the result, and returns child/memory/location references.

## Dependencies
Depends on `DAP`, `DAPError`, `EventHelper`, `JSONUtils`, `LLDBUtils`, protocol DAP/types/requests, and LLDB value/frame APIs.

## Integration points
Shares REPL mode with completions, variable references with scopes/variables/locations, and memory references with read/write memory handlers.

## Risks
Expression evaluation can run target code except in hover mode where variable-path lookup is preferred. Running commands updates focus thread and clears last variable expression.

## Test/build signals
Tests should cover command escape prefix, auto REPL mode, hover behavior, running-process rejection, persistent REPL values, child references, memory references, and pointer code locations.
