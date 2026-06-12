# Research: sources/llvm-project/libcxx/test/std/containers/sequences/deque/deque.cons/move_alloc.pass.cpp

## Purpose
This file is a libc++ runtime and/or constexpr conformance test for `std::deque` construction/assignment member `move_alloc`. It focuses on move construction with allocator behavior for `std::deque` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<deque>`; `deque(deque&& c, const allocator_type& a);`.

## Important APIs/Data Structures
- <deque>
- deque(deque&& c, const allocator_type& a);
- Primary container under test: `std::deque`.
- `MoveOnly` exercises move-only element construction, assignment, and insertion paths.
- `test_allocator` records allocator identity/statistics and can trigger allocator-specific paths.
- `min_allocator` repeats coverage with a minimal C++11 allocator model.

## Control Flow
- `main` invokes local helper tests, constructs representative containers, mutates or observes them, and uses assertions to validate the specified contract.
- Loop nests cover multiple sizes, offsets, and boundary positions so block-boundary and end-position behavior is represented.
- Move-only element paths are included to ensure the operation does not accidentally require copyability.
- Allocator-sensitive variants repeat the scenario with `min_allocator` or `test_allocator` to cover allocator integration.

## Dependencies
- Standard/library headers: `<deque>`, `<cassert>`.
- libc++ test-support headers: `"asan_testing.h"`, `"test_macros.h"`, `"MoveOnly.h"`, `"test_allocator.h"`, `"min_allocator.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::deque` under `test/std/containers/sequences`.
- Uses allocator test doubles to validate allocator propagation, construction, and storage behavior.
- Feeds sanitizer instrumentation checks for contiguous or double-ended contiguous container annotations.

## Risks
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.
- ASan container-boundary checks depend on sanitizer-aware test support and may not signal in non-ASan builds.
- Hardening tests are tied to libc++ assertion modes and are not pure standard-conformance checks.
- Deque internals are segmented; regressions often appear only at block boundaries, allocator boundaries, or after iterator invalidation.

## Test/Build Signals
- Expected result: normal libc++ `.pass.cpp` execution returns zero after all assertions hold.
- Lit annotations: `UNSUPPORTED: c++03`.
- Observed checks: 8 runtime `assert` checks, 16 libc++-specific `LIBCPP_ASSERT` checks.
