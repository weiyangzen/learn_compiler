# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_new_operators.h

## Purpose
Overrides global `new`/`delete` in a test translation unit to simulate allocation limits and allocation failure. This is used to verify exception handling and container behavior when allocations exceed a configured threshold.

## Important APIs/data structures
- `__gnu_test::get_new_limit()` returning a reference to the current byte threshold.
- `__gnu_test::set_new_limit(std::size_t)`.
- Global `operator new`, `operator new(std::size_t, const std::nothrow_t&)`, `operator delete`, optional sized delete, and nothrow delete.

## Control flow
- `operator new` throws `std::bad_alloc` if requested size exceeds the configured limit or `malloc` fails.
- Nothrow `new` returns null instead of throwing when the request exceeds the limit.
- `delete` variants delegate to `std::free`.
- The default threshold starts at 1 MiB and is stored in a function-local static.

## Dependencies
- `<new>`, `<cstdlib>`, and local `<testsuite_hooks.h>`.

## Integration points
- Included directly into tests that want unit-local global allocation overrides.
- Useful for checking strong exception guarantees, rollback logic, and bad-allocation paths in containers and algorithms.

## Risks
- Because it defines global allocation operators in a header, it must be used carefully to avoid multiple-definition or unintended global override effects across a larger program.
- The size-based heuristic is simplistic; it does not model fragmentation or cumulative allocation pressure.

## Test/build signals
- Sized delete support is conditional on `__cpp_sized_deallocation`.
- Runtime behavior depends entirely on whether the consuming test translation unit includes this header and links the resulting global operators.
