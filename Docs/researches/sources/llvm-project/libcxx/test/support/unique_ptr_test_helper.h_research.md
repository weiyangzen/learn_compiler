# Research: sources/llvm-project/libcxx/test/support/unique_ptr_test_helper.h

## Purpose
Defines unique_ptr fixtures for object lifetime counting, arrays, deleters, and incomplete-type tests.

## Important APIs/Data Structures
A and B counters, newValue<T>(), IncompleteType declarations, StoresIncomplete, doIncompleteTypeTest, INCOMPLETE_TEST_EPILOGUE, args_is_this_type.

## Control Flow
A/B update static counts outside constant evaluation. newValue selects scalar or array allocation. Incomplete-type tests construct StoresIncomplete before defining IncompleteType, then INCOMPLETE_TEST_EPILOGUE supplies definitions and destructor instantiations.

## Dependencies
Depends on <memory>, <type_traits>, test_macros.h, and deleter_types.h.

## Integration Points
Used by unique_ptr tests covering scalar/array allocation, polymorphic deletion, incomplete type destruction, custom deleters, and constexpr behavior.

## Risks
Static counters are global and require isolation. The epilogue macro must appear exactly in tests that need incomplete definitions; misuse can produce link errors or duplicate definitions.

## Test/Build Signals
Runtime assert count checks and compile/link behavior for incomplete unique_ptr destruction are the main signals.
