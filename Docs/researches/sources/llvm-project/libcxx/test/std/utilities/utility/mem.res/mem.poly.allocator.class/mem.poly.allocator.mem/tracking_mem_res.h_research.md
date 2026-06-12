# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.poly.allocator.class/mem.poly.allocator.mem/tracking_mem_res.h

## Purpose
This header provides a local tracking memory_resource test double used by pmr allocator tests. It is test infrastructure rather than a standalone lit test, but it is part of the listed pmr allocator test surface..

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::memory_resource`, `std::pmr::new_delete_resource`. Local helper types, aliases, or fixtures visible in this file are `TrackingMemRes`. These entities form the assertions for std::pmr::polymorphic_allocator behavior.

## Control Flow
The file is a reusable header helper. Control flow is supplied by member functions and overridden resource hooks exposed through `TrackingMemRes`; including tests instantiate it to record allocation, deallocation, and equality behavior.

## Dependencies
standard/library headers: `<cstddef>`, `<memory_resource>`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
header helper: validated indirectly by tests that include it.
