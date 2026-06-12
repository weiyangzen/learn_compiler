# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxVariant.cpp

## Purpose
Implements libc++ std::variant summary and synthetic active-value child.

## Important APIs/data structures
Defines LibcxxVariantSummaryProvider, LibcxxVariantFrontEndCreator, VariantFrontEnd, LibcxxVariantIndexValidity, VariantNposValue, LibcxxVariantGetIndexValidity, LibcxxVariantIndexValue, and LibcxxVariantGetNthHead. Important members are __impl_/__impl, __index, __data, recursive __tail, __head, and __value.

## Control flow
The summary finds __impl, validates __index against variant_npos using index byte size, walks __data.__tail repeatedly to the active alternative, extracts the template type from the head, and prints it. The synthetic frontend exposes one Value child when the variant is engaged and zero children for npos/invalid cases.

## Dependencies
Depends on LibCxxVariant.h, LibCxx.h, FormattersHelpers, CompilerType, LLDBAssert, LLVM ScopeExit, and optional handling.

## Integration points
Registered for libc++ variant to show the active alternative's type and value while hiding recursive union implementation details.

## Risks
Index byte-size handling differs between stable and optimized ABI modes. Recursive union field names and active type extraction are ABI-sensitive; valueless-by-exception npos must not expose stale storage.

## Test/build signals
No local tests. Validate active alternatives at several indices, valueless variants, optimized index sizes, invalid/corrupt indices, and synthetic child naming.
