# Research: sources/llvm-project/lldb/source/Target/ABI.cpp

## Purpose
Implements common ABI plugin discovery and default ABI helpers for return values, call setup fallbacks, address masking, and register-number augmentation.

## Important APIs/data structures
`ABI::FindPlugin` dispatches through `PluginManager`. `GetReturnValueObject` wraps ABI-specific return extraction and can persist the result through `PersistentExpressionState`. `RegInfoBasedABI` and `MCBasedABI` augment `DynamicRegisterInfo::Register` entries with EHFrame, DWARF, and generic register numbers.

## Control flow
Return-value handling calls `GetReturnValueObjectImpl`, optionally creates a constant value, then records persistent-expression flags based on the underlying `Value::ValueType`. `FixCodeAddress` and `FixDataAddress` apply process masks while preserving high-memory addresses. Register augmentation first prefers ABI register tables, or LLVM MC register metadata for MC-backed ABIs.

## Dependencies
Uses `PluginManager`, `CompilerType`, `TypeSystem`, `Thread`, `Target`, `ExpressionVariable`, `ValueObjectConstResult`, `DynamicRegisterInfo`, and LLVM `TargetRegistry`/`MCRegisterInfo`.

## Integration points
Used by expression calls, function return-value materialization, unwind fallback register recovery, dynamic register setup, and architecture-specific ABI plugins.

## Risks
Default trivial-call and LLVM IR return-value implementations are placeholders. Address masking assumptions are not correct for every architecture, so ABI subclasses must override as needed. Persistent return values require a language-specific persistent state.

## Test/build signals
Covered by ABI plugin tests, expression persistent-result tests, return-value tests, register-number mapping checks, and architecture-specific address-mask tests.
