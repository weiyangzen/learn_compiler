# Research: sources/llvm-project/libcxx/test/std/containers/sequences/deque/deque.special/swap_noexcept.pass.cpp

## Purpose
This file is a libc++ runtime and/or constexpr conformance test for `std::deque` specialized algorithm/swap behavior `swap_noexcept`. It focuses on swap noexcept behavior for `std::deque` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<deque>`; `void swap(deque& c)`.

## Important APIs/Data Structures
- <deque>
- void swap(deque& c)
- noexcept(!allocator_type::propagate_on_container_swap::value ||
- __is_nothrow_swappable<allocator_type>::value);
- In C++17, the standard says that swap shall have:
- noexcept(allocator_traits<Allocator>::is_always_equal::value);
- In C++14, if POCS is set, swapping the allocator is required not to throw
- if the allocators are always equal, then the swap can be noexcept
- Primary container under test: `std::deque`.
- `MoveOnly` exercises move-only element construction, assignment, and insertion paths.
- `test_allocator` records allocator identity/statistics and can trigger allocator-specific paths.
- Local named helpers/types include `some_alloc`, `some_alloc2`, `T`, `swap`, `allocate`, `deallocate`.

## Control Flow
- `main` invokes local helper tests, constructs representative containers, mutates or observes them, and uses assertions to validate the specified contract.
- Move-only element paths are included to ensure the operation does not accidentally require copyability.
- Local helpers/data types in play: `some_alloc`, `some_alloc2`, `T`, `swap`, `allocate`, `deallocate`.

## Dependencies
- Standard/library headers: `<deque>`, `<utility>`, `<cassert>`.
- libc++ test-support headers: `"test_macros.h"`, `"MoveOnly.h"`, `"test_allocator.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::deque` under `test/std/containers/sequences`.
- Uses allocator test doubles to validate allocator propagation, construction, and storage behavior.

## Risks
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.

## Test/Build Signals
- Expected result: normal libc++ `.pass.cpp` execution returns zero after all assertions hold.
- Lit annotations: `UNSUPPORTED: c++03`.
- Observed checks: 6 compile-time `static_assert` checks.
