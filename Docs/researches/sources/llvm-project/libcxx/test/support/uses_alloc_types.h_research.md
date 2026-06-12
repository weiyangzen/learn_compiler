# Research: sources/llvm-project/libcxx/test/support/uses_alloc_types.h

## Purpose
Builds a family of instrumented types for testing uses-allocator construction forms.

## Important APIs/Data Structures
UsesAllocatorType enum, UA_None/UA_AllocArg/UA_AllocLast, toString, checkConstruct, checkConstructionEquiv, detail::TakeNArgs, UsesAllocatorTestBaseStorage, UsesAllocatorTestBase, UsesAllocatorV1/V2/V3, NotUsesAllocator, AllocLastTag.

## Control Flow
Constructors record the selected construction form, argument TypeID, and allocator value. V1 supports allocator_arg and intentionally fails if alloc-last is considered; V2 supports alloc-last; V3 supports both; NotUsesAllocator lacks allocator_type so automatic uses-allocator construction should not trigger.

## Dependencies
Depends on <cassert>, <cstdlib>, <memory>, test_macros.h, test_workarounds.h, and type_id.h.

## Integration Points
Used by tuple, pair, optional, variant, containers, and allocator-aware construction tests to verify standard uses_allocator_construction_args behavior.

## Risks
The overload sets are intentionally tricky; simplifying SFINAE or constructor templates can remove negative coverage. Non-default-constructible allocator storage uses manual union lifetime management.

## Test/Build Signals
Runtime checkConstruct/checkConstructionEquiv assertions and compile-time constructor viability are the signals.
