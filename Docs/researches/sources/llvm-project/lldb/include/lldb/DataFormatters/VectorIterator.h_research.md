# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/VectorIterator.h

## Purpose
Declares a synthetic front end for iterator-like vector values.

## Important APIs/Data Structures
`VectorIteratorSyntheticFrontEnd` derives from `SyntheticChildrenFrontEnd`. It stores an `ExecutionContextRef`, item-name list, and current item value object. APIs implement `CalculateNumChildren`, `GetChildAtIndex`, `Update`, and `GetIndexOfChildWithName`.

## Control Flow
When bound to an iterator value object, `Update` resolves the item state. Child count and child lookup expose named items from `m_item_names` through the synthetic interface.

## Dependencies
Uses `TypeSynthetic`, `ExecutionContext`, `ConstString`, `SmallVector`, and `ValueObjectSP`.

## Integration Points
Used by vector or iterator data formatters that present dereferenced/current iterator state as synthetic children.

## Risks
Iterator internals vary by standard library and target ABI. Cached item values must be invalidated when the backend changes.

## Test/Build Signals
Tests should cover valid, end, invalid, and optimized-out iterators plus name-to-index lookup and update cache behavior.
