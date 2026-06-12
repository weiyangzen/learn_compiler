# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.multimap/helpers.h

## Purpose
Provides shared helper routines for the `flat_multimap` test directory. It defines invariant checks, possible-value checks for unspecified equivalent ordering, and reusable exception-safety probes for emplacement, range insertion, and erasure.

## Important APIs/Data Structures
The researched surface is the libc++ `<flat_map>` `std::flat_multimap` test area. Source-local API comments identify this target surface: the file is organized around source-local helper declarations. Important local entry points/helpers are `check_invariant`, `check_possible_values`, `test_emplace_exception_guarantee`, `test_insert_range_exception_guarantee`, `test_erase_exception_guarantee`. The tests primarily reason about sorted flat storage, equivalent-key duplicate groups, proxy pair references, iterator categories, allocator-aware sequence containers, and comparator state.

## Control Flow
Tests pass lambdas into the helper functions; the helpers construct throwing backing containers, trigger operations, catch exceptions, and validate libc++'s documented recovery behavior. For `.pass.cpp` files, `main` invokes local `test` helpers and relies on `assert`/`ASSERT_SAME_TYPE` checks; for `.compile.pass.cpp` files, the translation unit is the test and failures are compile-time constraint or type errors. It does not add a broad constexpr execution path beyond the compile/runtime checks in the file.

## Dependencies
This report is based only on the assigned source file and its directly included test support as named by the file. Dependency signals are local includes/source dependencies: `algorithm`, `cassert`, `string`, `vector`, `flat_map`, `ranges`, `type_traits`, `../flat_helpers.h`, `test_allocator.h`, `test_macros.h`; the shared `flat_multimap/helpers.h` invariant and exception-safety helpers; transparent comparator test support; allocator test support for propagation and overload participation.

## Integration Points
The file integrates with libc++'s lit test suite for C++23-and-newer flat associative container support. It is intended to catch regressions in the public `std::flat_multimap` API while also exercising libc++ implementation choices such as proxy references, sorted-equivalent fast paths, allocator rebinding, and invariant restoration for paired flat storage.

## Risks
Risks include helpers baking in libc++-specific behavior such as clearing on unsafe-container failures, so they should not be mistaken for pure standard wording tests. Cross-cutting risks in this area are sorted-order drift between the exposed range and `keys()`/`values()`, duplicate-entry loss, overloads participating when constraints should reject them, and constexpr/runtime behavior diverging across backing containers.

## Test/Build Signals
This is a runtime libc++ test. Lit directives/signals: no special lit directives beyond the file suffix. The source contains approximately 12 runtime `assert` calls and 0 `static_assert` checks. A passing signal is successful compilation under the supported standard modes and, for runtime tests, normal process exit after all assertions over the selected backing-container matrix complete.
