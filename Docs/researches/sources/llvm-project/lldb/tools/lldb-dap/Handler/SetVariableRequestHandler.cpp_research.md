# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetVariableRequestHandler.cpp

## Purpose
This handler implements DAP `setVariable`, assigning a new value to a child inside a variable container and returning the updated variable metadata for the client UI.

## Important APIs/Data Structures
- `SetVariableRequestHandler::Run` consumes `SetVariableArguments` and produces `SetVariableResponseBody`.
- `EvaluateExpression` evaluates the incoming value either in the owning frame or target-global scope.
- `dap.reference_storage.FindVariable` resolves `variablesReference` plus `name` to an `lldb::SBValue`.
- `VariableDescription` computes display value, type, summaries, and child metadata.
- `SendInvalidatedEvent`, `SendMemoryEvent`, `ValuePointsToCode`, and `PackLocation` update client state after mutation.

## Control Flow
The handler first rejects invalid variable references and the special `(Return Value)` pseudo-variable. It resolves the named variable from reference storage, trims and evaluates the requested value as an expression, then uses either the evaluated value or raw expression text with `SBValue::SetValueFromCString`. After a successful write it builds the response display fields, inserts the updated value into reference storage to obtain a fresh child reference, emits child counts and memory/location references when available, sends invalidation and memory events, and returns the response body.

## Dependencies
The file depends on adapter state from `DAP.h`, protocol request/event/type definitions, `JSONUtils.h` for variable descriptions and location packing, and LLDB `SBTarget`, `SBFrame`, `SBValue`, and `SBError` APIs.

## Integration Points
The result's `variablesReference` extends the suspended-state object graph used by subsequent `variables` requests. Invalidated and memory events integrate with clients that cache variable trees or memory views. Expression evaluation integrates with LLDB's language/runtime expression parser rather than doing string assignment locally.

## Risks
Evaluating `args.value` can have side effects or fail differently from direct assignment text. If expression evaluation produces an invalid result, the raw trimmed string is used, which may be right for literals but surprising for complex expressions. The handler always inserts a new variable reference because it does not know the old index, so stale client references must be invalidated correctly.

## Test/Build Signals
Tests should cover scalar assignment, expression assignment, child-bearing variables, invalid references, return-value rejection, memory-reference emission, and client invalidation events. Build coverage should include protocol `SetVariableResponseBody` JSON serialization and `JSONUtils` helpers.
