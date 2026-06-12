# Research: sources/llvm-project/libcxx/test/std/containers/sequences/deque/deque.cons/move_assign_noexcept.compile.pass.cpp

## Purpose
This file is a libc++ compile-time conformance test for `std::deque` construction/assignment member `move_assign_noexcept.compile`. It focuses on move-assignment noexcept properties behavior for `std::deque` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<deque>`; `deque& operator=(deque&& c)`.

## Important APIs/Data Structures
- <deque>
- deque& operator=(deque&& c)
- noexcept(
- allocator_type::propagate_on_container_move_assignment::value &&
- is_nothrow_move_assignable<allocator_type>::value);
- Primary container under test: `std::deque`.
- `MoveOnly` exercises move-only element construction, assignment, and insertion paths.
- `test_allocator` records allocator identity/statistics and can trigger allocator-specific paths.
- Local named helpers/types include `always_equal_alloc`, `not_always_equal_alloc`, `T`, `allocate`.

## Control Flow
- This is a compile-only positive test: declarations and `static_assert`s are instantiated, and success is compile/link acceptance rather than runtime output.
- Move-only element paths are included to ensure the operation does not accidentally require copyability.
- Local helpers/data types in play: `always_equal_alloc`, `not_always_equal_alloc`, `T`, `allocate`.

## Dependencies
- Standard/library headers: `<deque>`.
- libc++ test-support headers: `"test_macros.h"`, `"MoveOnly.h"`, `"test_allocator.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::deque` under `test/std/containers/sequences`.
- Uses allocator test doubles to validate allocator propagation, construction, and storage behavior.

## Risks
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.
- Deque internals are segmented; regressions often appear only at block boundaries, allocator boundaries, or after iterator invalidation.

## Test/Build Signals
- Expected result: compile-only pass; no runtime assertions are required beyond successful instantiation.
- Lit annotations: `UNSUPPORTED: c++03`.
- Observed checks: 5 compile-time `static_assert` checks.
