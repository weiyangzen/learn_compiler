# Research: sources/llvm-project/lldb/source/Expression/ExpressionVariable.cpp

## Purpose
`ExpressionVariable.cpp` implements base expression variable storage helpers and persistent expression-state symbol registration. It supports frozen value byte access and remembers addresses of JITted expression functions/globals for later lookups.

## Important APIs/Data Structures
- `ExpressionVariable::ID` and `PersistentExpressionState::ID` are static type identifiers.
- `ExpressionVariable` stores flags and a frozen `ValueObject` (`m_frozen_sp`) defined in the header.
- `ExpressionVariable::GetValueBytes` ensures frozen data is materialized and returns a mutable byte pointer.
- `PersistentExpressionState::m_symbol_map` maps symbol names to JIT remote addresses.
- `PersistentExpressionState::m_execution_units` retains registered `IRExecutionUnitSP` instances.

## Control Flow
`GetValueBytes` asks the frozen value for byte size, grows/materializes its backing data if needed, and returns the data start pointer or null for zero/unknown size. `LookupSymbol` is a direct map lookup returning `LLDB_INVALID_ADDRESS` on miss. `RegisterExecutionUnit` retains the execution unit, then records externally visible JITted functions and all valid-address JITted globals, logging each registration.

## Dependencies
The file depends on `ExpressionVariable.h`, `IRExecutionUnit`, `Target`, LLDB logging, `Mangled`, and LLVM `expectedToOptional`.

## Integration Points
`IRExecutionUnit::FindInUserDefinedSymbols` consults target persistent symbols; this persistent state is part of keeping JITted expression artifacts reachable. Expression result variables and persistent variables use `GetValueBytes` to expose stored values to materialization or display code.

## Risks
`GetValueBytes` assumes `m_frozen_sp` is valid; invalid frozen state would dereference null. Returning mutable data from an internal extractor requires callers to respect lifetime and size. Symbol registration skips the main function name and invalid remote addresses, so missing remote address propagation breaks later expression reuse. Global names are demangled through `Mangled`, affecting lookup keys.

## Test/Build Signals
Tests should cover persistent expression variables, repeated expressions referencing prior JITted symbols, frozen value byte access, zero-sized values, and logging of JITted function/global registration. Build signals follow `IRExecutionUnit::JittedFunction`, `JittedGlobalVariable`, and `ValueObject` data APIs.
