# Research: sources/llvm-project/flang/include/flang/Runtime/descriptor-consts.h

## Purpose
Defines descriptor ABI constants, basic descriptor-related aliases, and a target-independent maximum descriptor size calculation used by generated code and runtime helpers.

## Important APIs/Data Structures
- `_CFI_ADDENDUM_FLAG`, `_CFI_ALLOCATOR_IDX_SHIFT`, and `_CFI_ALLOCATOR_IDX_MASK` encode descriptor extra/addendum and allocator index metadata.
- Aliases: `SubscriptValue = ISO::CFI_index_t` and imported `TypeCategory`.
- Forward declarations: `Descriptor` and `typeInfo::DerivedType`.
- `typeInfo::TypeParameterValue = std::int64_t`.
- `MaxDescriptorSizeInBytes(rank, addendum, lengthTypeParameters)` estimates descriptor storage requirements.

## Control Flow
`MaxDescriptorSizeInBytes` computes base C descriptor bytes plus per-rank dimension bytes and optional addendum/length-parameter bytes. There is no dynamic runtime control flow beyond constexpr arithmetic.

## Dependencies
Includes common Fortran constants, ISO C descriptor wrapper, API attributes, `<cstddef>`, and `<cstdint>`.

## Integration Points
Used by lowering to allocate descriptor storage for runtime calls and by other runtime headers that need descriptor type/category aliases. Allocatable, pointer, support, and array-constructor APIs rely on these ABI definitions.

## Risks
The size computation is ABI-sensitive and intentionally at least as large as the largest supported target descriptor. Underestimation would corrupt generated stack/global descriptor storage. Allocator bit constants must stay synchronized with descriptor implementation.

## Test/Build Signals
Build tests should static-check descriptor size assumptions for supported ranks/addenda. Runtime tests involving high-rank arrays, length type parameters, and non-default allocators help catch layout mismatches.
