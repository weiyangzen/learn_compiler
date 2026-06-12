# Research: sources/llvm-project/lldb/include/lldb/Expression/Expression.h

## Purpose
Defines the base abstraction for LLDB expressions, including parser-facing source text, execution metadata, validation policy, and JIT address state.

## Important APIs/Data Structures
`Expression` exposes `Text`, `FunctionName`, `Language`, `GetMaterializer`, `DesiredResultType`, `NeedsValidation`, `NeedsVariableResolution`, options, execution lifecycle hooks, type-system helper, and LLVM-style RTTI. It stores target/process weak pointers and JIT start/end addresses. `FunctionCallLabel` encodes/decodes labels for function calls in JITted expressions with discriminator, module id, symbol id, and lookup name.

## Control Flow
Concrete expression subclasses provide complete translation-unit text and execution function name. Parsers compile or interpret that text, update JIT addresses, and execution calls lifecycle hooks before/after running.

## Dependencies
Uses `ExpressionTypeSystemHelper`, `Target`, `Process`, `Materializer`, `EvaluateExpressionOptions`, source-language types, LLVM formatting, and LLDB IDs.

## Integration Points
Expression command, function calling, language-specific user expressions, and JIT materialization build on this base class.

## Risks
Subclasses must return valid translation-unit text and a matching function name. Function-call label parsing must preserve names containing colons by keeping the name last.

## Test/Build Signals
Tests should cover subclass parsing contracts, validation flags, lifecycle hooks, JIT address reporting, and `FunctionCallLabel` round trips/error cases.
