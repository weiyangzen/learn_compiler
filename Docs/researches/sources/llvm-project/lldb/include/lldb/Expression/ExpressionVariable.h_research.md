# Research: sources/llvm-project/lldb/include/lldb/Expression/ExpressionVariable.h

## Purpose
Models variables created or referenced during expression evaluation, plus lists and persistent expression state.

## Important APIs/Data Structures
`ExpressionVariable` stores flags, a frozen host-memory `ValueObjectSP`, and optional live inferior-memory `ValueObjectSP`. It exposes name, byte size, value bytes, register/compiler type access, value update, and address transfer. Flags describe LLDB allocation, program references, allocation need, freeze-drying, persistence in target, references, and bare registers. `ExpressionVariableList` manages vectors of variables. `PersistentExpressionState` creates/removes persistent variables, generates names, looks up persistent decl types and symbols, and registers execution units.

## Control Flow
Expression materialization creates variables with live/frozen value objects. After execution, values may be freeze-dried from target memory, kept in target, or registered persistently for later expressions.

## Dependencies
Uses `ConstString`, `ValueObject`, `Value`, `CompilerType`, `RegisterInfo`, `IRExecutionUnit`, LLVM DenseMap, optional values, sets, and RTTI.

## Integration Points
Expression materializers, persistent variables like `$0`, function-call results, and JIT execution-unit symbol lookup use these classes.

## Risks
Public flag/value members are marked as intended-private, increasing misuse risk. Frozen/live address transfer must preserve synthetic provider behavior without stale inferior addresses.

## Test/Build Signals
Tests should cover persistent name generation, variable lookup/removal, freeze-dry/keep-in-target flags, register-backed variables, symbol lookup from registered execution units, and address transfer.
