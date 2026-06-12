# Research: sources/llvm-project/lldb/include/lldb/ValueObject/ValueObjectDynamicValue.h

## Purpose
Declares the `ValueObject` wrapper that presents a parent value using dynamic runtime type information.

## Important APIs/Data Structures
`ValueObjectDynamicValue` stores dynamic policy, dynamic type/name, use type, address, type implementation, and flags for execution-context validity. It overrides type, size, child count, scope, variable, data mutation, declaration, language flags, and dynamic/static view APIs.

## Control Flow
When requested, a parent value creates a dynamic value wrapper. `UpdateValue` computes dynamic type/address and refreshes value data. Calls for static value return the parent, while dynamic queries report wrapper-specific state.

## Dependencies
Depends on `Address`, `CompilerType`, `Type`, `ConstString`, `ValueObject`, LLDB enums/forward/private enums, and optional.

## Integration Points
Used by Objective-C/C++/language runtime support and user settings that prefer dynamic types over declared static types.

## Risks
Dynamic type discovery depends on live process/runtime state and can be invalid across stops. Wrapper parent behavior intentionally forwards to the parent parent, affecting tree navigation. Mutation must target the correct live object.

## Test/Build Signals
Tests should cover dynamic type discovery, runtime failures, static fallback, child counts, mutation through dynamic wrappers, and stop-ID invalidation.
