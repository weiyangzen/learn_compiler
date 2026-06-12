# Research: sources/llvm-project/libcxx/test/libcxx/utilities/allocator.adaptor/scoped_allocator.nodiscard.verify.cpp

## Purpose
Verifies selected `std::scoped_allocator_adaptor` member functions are marked `[[nodiscard]]`.

## Important APIs/Data Structures
`std::scoped_allocator_adaptor`, `std::allocator`, `inner_allocator`, `outer_allocator`, `allocate`, `max_size`, and `select_on_container_copy_construction`.

## Control Flow
A `.verify.cpp` function discards return values from allocator accessors and allocation-related functions, with an expected nodiscard warning on each line.

## Dependencies
Includes `<memory>` and `<scoped_allocator>`; requires C++11 or newer.

## Integration Points
Protects libc++ API annotations on allocator adaptor operations where ignored results likely indicate a bug.

## Risks
Diagnostic wording must match Clang's nodiscard warning. The test is compile-only and does not validate allocator behavior.

## Test/Build Signals
Passing means all listed calls trigger expected nodiscard diagnostics.
