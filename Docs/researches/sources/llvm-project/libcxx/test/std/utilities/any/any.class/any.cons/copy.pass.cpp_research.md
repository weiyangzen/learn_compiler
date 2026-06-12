# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.cons/copy.pass.cpp

## Purpose
This libc++ conformance test validates `std::any` copy construction. It checks empty copies, copying small and large stored objects, independence between the source and destination, and exception safety when the contained type throws during copy construction.

## Important APIs/Data Structures
The central API is `std::any::any(std::any const&)`. The test uses helper types `small`, `large`, `small_throws_on_copy`, and `large_throws_on_copy` from `any_helpers.h`, along with counters such as `Type::count` and `Type::copied`. `DisableAllocationGuard` from `count_new.h` asserts that small-object copy construction does not allocate.

## Control Flow
`main` runs `test_copy` for small and large storage cases, then `test_copy_empty`, then exception tests for throwing small and large types. `test_copy` constructs an `any`, copy-constructs a second one, mutates both independently, resets the source, and verifies object counts return to zero. `test_copy_throws` confirms a throwing copy leaves the source intact and does not leak the partially constructed destination.

## Dependencies
The file depends on `<any>`, `<cassert>`, `any_helpers.h`, `count_new.h`, and `test_macros.h`. Exceptions are compiled out behind `TEST_HAS_NO_EXCEPTIONS`.

## Integration Points
It integrates with the libc++ test suite as a `.pass.cpp` executable for C++17 and newer. It exercises the implementation's small-object optimization, manager cloning path, and allocation behavior through the shared test helpers.

## Risks
The test is sensitive to implementation-defined details allowed by the standard, especially whether small types are stored inline. It also relies on helper counters being reset correctly; missed resets could cause misleading failures. Exception tests are skipped in no-exception configurations, leaving that path untested there.

## Test/Build Signals
The `UNSUPPORTED: c++03, c++11, c++14` marker restricts the test to standards where `<any>` exists. Passing requires all runtime `assert` checks to hold and the allocation guard not to detect unexpected allocations.
