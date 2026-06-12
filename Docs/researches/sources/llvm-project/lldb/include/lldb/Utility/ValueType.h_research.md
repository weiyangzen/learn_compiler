# Research: sources/llvm-project/lldb/include/lldb/Utility/ValueType.h

## Purpose
Provides constexpr helpers for mapping between LLDB base value types and their synthetic variants.

## Important APIs/Data Structures
Functions are `GetBaseValueType`, `GetSyntheticValueType`, and `IsSyntheticValueType`, operating on `lldb::ValueType`.

## Control Flow
`GetBaseValueType` strips the synthetic marker for synthetic child/variable/local/global/register value types. `GetSyntheticValueType` maps base value types to synthetic equivalents. `IsSyntheticValueType` checks whether a value type already represents a synthetic view.

## Dependencies
Depends on `lldb/lldb-enumerations.h` for `ValueType` enum values.

## Integration Points
Used by `ValueObject` and formatting/synthetic-child layers to keep static and synthetic object kinds distinguishable while still mapping back to original semantic categories.

## Risks
Any new `ValueType` enum requires these helpers to be updated, or synthetic displays may be misclassified. Because functions are constexpr, mistakes propagate widely at compile time.

## Test/Build Signals
Tests should enumerate all synthetic/base pairs, unknown values, and idempotence of base stripping.
