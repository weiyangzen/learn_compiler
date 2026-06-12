# Research: sources/llvm-project/lldb/source/Expression/Expression.cpp

## Purpose
`Expression.cpp` implements the base `Expression` constructors and serialization/parsing helpers for `FunctionCallLabel`, a compact label used to identify functions by module/symbol metadata during expression calls.

## Important APIs/Data Structures
- `Expression::Expression(Target &)` and `Expression::Expression(ExecutionContextScope &)` store a weak target pointer and initialize JIT address bounds to `LLDB_INVALID_ADDRESS`.
- `FunctionCallLabel::fromString` parses labels into discriminator, module id, symbol id, and lookup name.
- `FunctionCallLabel::toString` serializes labels using the expected prefix and hex ids.
- `llvm::format_provider<FunctionCallLabel>` provides structured formatting for logs/errors.

## Control Flow
Constructors assert that a target can be obtained because expressions require target context. `fromString` splits the label on colons with a maximum of four splits, validates component count and prefix, parses module and symbol ids as integers, then returns a populated label or an LLVM string error. `toString` formats fields back into the canonical label.

## Dependencies
The file depends on `Expression.h`, `ExecutionContextScope`, `Target`, LLVM `SmallVector`, string helpers, `StringRef`, `Expected`, and formatting support.

## Integration Points
`IRExecutionUnit::FindSymbol` recognizes names starting with the function-call-label prefix and calls `FunctionCallLabel::fromString` to resolve exact debug-info-backed call targets. Function-call expression infrastructure stores JIT range metadata initialized by the base `Expression`.

## Risks
The label format is positional and colon-delimited; lookup names containing unexpected colon structure would affect parsing unless already encoded upstream. Parsing requires exactly five components and returns hard errors for malformed labels. Target assertions in constructors mean callers must not create expressions from incomplete execution contexts.

## Test/Build Signals
Tests should cover valid label round trips, malformed labels, wrong prefixes, invalid numeric ids, and fallback symbol lookup when label resolution fails. Build signals include changes to `FunctionCallLabelPrefix`, user-id types, and LLVM formatting APIs.
