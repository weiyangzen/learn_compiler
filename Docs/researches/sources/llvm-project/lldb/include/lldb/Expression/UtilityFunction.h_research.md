# Research: sources/llvm-project/lldb/include/lldb/Expression/UtilityFunction.h

## Purpose
Declares an `Expression` subclass for helper functions LLDB injects into the target, such as runtime support snippets used by higher-level features.

## Important APIs/Data Structures
`UtilityFunction`, `Install`, `GetFunctionAddress`, `ContainsAddress`, `Text`, `FunctionName`, `GetDeclMap`, validation/variable-resolution overrides, and members for text, name, JIT range, parser, and execution unit.

## Control Flow
A utility function is created from source text and a function name. `Install` compiles/JITs it in a target context, records the generated address range, and later callers query whether an address belongs to the installed helper.

## Dependencies
Uses base `Expression` plus LLDB target, parser, execution-unit, and diagnostic types via forward/private headers.

## Integration Points
Shares parser/JIT infrastructure with user expressions and function calls, but represents reusable debugger-internal code rather than user-entered source.

## Risks
The installed address range must match the JIT output exactly for `ContainsAddress`. Utility code generally bypasses validation and variable resolution, so source text must be self-contained and trusted.

## Test/Build Signals
Tests should install helpers, verify callable addresses and address-range membership, and exercise compilation diagnostics for bad helper source.
