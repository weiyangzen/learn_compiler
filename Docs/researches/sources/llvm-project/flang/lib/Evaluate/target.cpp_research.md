# Research: sources/llvm-project/flang/lib/Evaluate/target.cpp

## Purpose

`target.cpp` implements `TargetCharacteristics`, Flang's evaluator-side description of target-supported intrinsic kinds, byte sizes, alignments, endian flags, subnormal behavior, rounding mode, and selected-kind intrinsic queries. It lets constant folding and semantic evaluation answer target-dependent Fortran questions.

## Important APIs and Data Structures

- `TargetCharacteristics` owns per-category/per-kind `byteSize_` and `align_` tables plus `maxByteSize_`, `maxAlignment_`, endian/architecture flags, subnormal controls, and rounding state.
- Type availability methods include `CanSupportType()`, `EnableType()`, `DisableType()`, `GetByteSize()`, `GetAlignment()`, and `IsTypeEnabled()`.
- Target flags are configured with `set_isBigEndian()`, `set_isPPC()`, `set_isSPARC()`, `set_areSubnormalsFlushedToZero()`, `set_hasSubnormalFlushingControl()`, `set_hasSubnormalExceptionSupport()`, and `set_roundingMode()`.
- Selected-kind APIs implement `SelectedIntKind()`, `SelectedLogicalKind()`, and `SelectedRealKind()`.
- Internal visitors `SelectedIntKindVisitor`, `SelectedLogicalKindVisitor`, and `SelectedRealKindVisitor` search the compile-time intrinsic type lists.

## Control Flow

The constructor enables all valid intrinsic kinds for integer, real, complex, character, logical, and unsigned categories. Byte size comes from common type-kind tables, and complex alignment defaults to the alignment of its real component. Host little-endian state initializes `isBigEndian_`, and subnormal flushing defaults to false.

Selected-kind calls use `common::SearchTypes()` over category-specific type lists. Integer and logical selection return the first enabled kind meeting the requested decimal range or bit width, otherwise `-1`. Real selection rejects non-binary radix with `-5`, returns a kind that satisfies precision and exponent range, or returns the standard negative code indicating whether precision, range, both, or neither could be satisfied independently.

## Dependencies

This file depends on `flang/Evaluate/target.h`, common type-kind metadata, evaluator scalar type definitions, and `flang/Evaluate/type.h`. It uses `Scalar<T>` static properties such as `RANGE`, `PRECISION`, and bit size.

## Integration Points

`TargetCharacteristics` is held by `FoldingContext` and consumed by type measurement, intrinsic folding, selected-kind intrinsics, interoperability checks, and descriptor/layout-related decisions. `type.cpp` calls it for intrinsic byte size and alignment, and expression folding uses its rounding and subnormal settings.

## Risks

Kind enablement is represented by nonzero alignment, so disabling a type only clears alignment and leaves byte size intact. Selected-kind behavior depends on the ordering of type lists in common metadata. Real selected-kind negative return codes encode standard semantics and are easy to regress. Constructor defaults use host endianness until frontend target setup overrides them.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate`. Behavioral signals include correct `SELECTED_INT_KIND`, `SELECTED_REAL_KIND`, `SELECTED_LOGICAL_KIND`, enabled/disabled kind handling, target byte-size/alignment queries, endian-sensitive static data behavior, and folding differences for subnormal/rounding target options.
