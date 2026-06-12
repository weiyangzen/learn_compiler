# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/priority.queue/priqueue.cons/deduct.pass.cpp

## Purpose
This runtime/compile pass test covers class template argument deduction for std::priority_queue. The in-file standard synopsis/comment points at: `<queue>`.

## Important APIs/Data Structures
Documented API under test: `<queue>`. Important symbols and fixtures appearing in the file: `std::vector`, `std::priority_queue`, `std::greater`, `std::is_same_v`, `std::deque`, `std::allocator`, `std::uses_allocator_v`, `std::move`, `std::from_range`, `std::less`, `std::output_iterator_tag`, `Compare`, `Container`, `InputIterator`. The underlying data structure is the priority-queue adaptor over a sequence container, with comparator-controlled heap semantics.

## Control Flow
`main` constructs the adaptor/container instances, performs the operation named by the file, and checks postconditions with `assert` or `static_assert`. Runtime control is assertion-driven: construction or mutation is followed immediately by size, value-order, allocator, or equality checks. Compile-time control uses `static_assert` to lock concepts, type aliases, deduction results, or noexcept properties.

## Dependencies
Standard/library includes: `cassert`, `climits`, `cstddef`, `iterator`, `queue`, `vector`. Local test-support includes: `deduction_guides_sfinae_checks.h`, `test_macros.h`, `test_iterators.h`, `test_allocator.h`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised. Uses libc++ allocator test fixtures to validate behavior beyond the default standard allocator. Uses custom iterator wrappers to verify behavior across iterator categories and sentinels. Relies on `test_macros.h` for standard-version feature gates and portable test annotations.

## Risks
Priority-queue tests are sensitive to heap ordering and comparator preservation; a container can hold the right elements while violating heap invariants or top ordering. Allocator-aware overloads can regress through incorrect allocator propagation, wrong selected constructor, or missing `uses_allocator` participation. CTAD coverage can be brittle because small overload-set changes may pick a different guide or turn intended ill-formed cases into valid ones.

## Test/Build Signals
File suffix marks this as a runtime/compile pass test. Lit annotations: UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME. Assertion signal: 69 runtime `assert` call(s) and 58 `static_assert` occurrence(s). The test branches on `TEST_STD_VER`, so standard-version coverage is part of the signal.
