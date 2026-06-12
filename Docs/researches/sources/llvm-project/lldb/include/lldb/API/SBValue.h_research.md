# Research: sources/llvm-project/lldb/include/lldb/API/SBValue.h

## Purpose
`SBValue` is the public handle for variables, expression results, registers, constants, and child values. It exposes identity, type, value text, formatting, dynamic/synthetic views, children, data, address, declaration, expression paths, evaluation, watching, and execution context.

## Important APIs/Data Structures
Major APIs include `GetError`, `GetID`, name/type/size getters, `GetValueAsSigned/Unsigned/Address`, summary/object description, parent/dynamic/static/synthetic views, format and formatter getters, child access, casts, expression-path lookup, `AddressOf`, data read/write, `Clone`, declaration, child counts, target/process/thread/frame access, `Dereference`, `Persist`, `GetDescription`, `EvaluateExpression`, `Watch`, and `GetVTable`. It wraps `ValueImplSP` and uses locking helpers.

## Control Flow
Frames, targets, expressions, registers, and type APIs produce values. Clients inspect display data, navigate children, cast/dereference, set data or string values, evaluate expressions relative to the value, or create watchpoints.

## Dependencies
Includes `SBData.h`, `SBDefines.h`, and `SBType.h`; uses many SB wrappers including error, stream, frame, target, process, thread, watchpoint, expression options, and data formatter types.

## Integration Points
Central to `SBFrame` variable/register APIs, `SBTarget` expression/global APIs, formatter categories, watchpoints, and scripting.

## Risks
Values can be stale, out of scope, synthetic, dynamic, or require process memory reads. Child generation and expression evaluation can be expensive or state-changing.

## Test/Build Signals
Tests should cover locals/registers/expression values, dynamic and synthetic views, formatting, child navigation, data mutation, stale/out-of-scope values, watchpoint creation, and expression evaluation with options.
