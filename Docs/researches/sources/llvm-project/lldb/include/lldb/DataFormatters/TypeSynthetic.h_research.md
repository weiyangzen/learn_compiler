# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/TypeSynthetic.h

## Purpose
Defines synthetic child providers and front ends that present transformed children or synthetic values for complex types.

## Important APIs/Data Structures
`SyntheticChildrenFrontEnd` declares child count, child lookup, name-to-index, update/cache-state, `MightHaveChildren`, synthetic value/type name, and helper constructors for expression/address/data children. `SyntheticValueProviderFrontEnd` supplies only a synthetic value. `SyntheticChildren` stores matching flags, pointer depth, revision, and front-end factory. Implementations include `TypeFilterImpl`, C++ synthetic children, scripted synthetic children, and bytecode synthetic children.

## Control Flow
Formatter lookup returns a `SyntheticChildren` provider. `ValueObjectSynthetic` asks for a front end bound to a backend value, calls `Update`, then queries child count and children by index/name.

## Dependencies
Uses `FormatterBytecode`, `StructuredData`, `ValueObject`, `ExecutionContext`, `CompilerType`, `DataExtractor`, LLVM errors, and LLDB child-cache/type-option enums.

## Integration Points
Used by type filter/synthetic commands, scripted providers, embedded bytecode formatters, vector iterators, and value-object child display.

## Risks
Front-end cache state must match backend changes. Synthetic children can execute expressions or read memory, so errors and target lifetime must be handled safely.

## Test/Build Signals
Tests should cover filters, C++ providers, scripted providers, bytecode providers, update cache states, custom subscripting, synthetic values, and pointer/reference skip flags.
