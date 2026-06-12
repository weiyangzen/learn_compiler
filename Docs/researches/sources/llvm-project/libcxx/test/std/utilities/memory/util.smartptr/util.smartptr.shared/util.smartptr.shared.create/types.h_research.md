# Research: sources/llvm-project/libcxx/test/std/utilities/memory/util.smartptr/util.smartptr.shared/util.smartptr.shared.create/types.h

## Purpose
This file belongs to the libc++ `shared pointer creation helpers` conformance area and provides local test-only fixture types used by neighboring smart-pointer constructor or creation tests.

## Important APIs and Data Structures
Primary standard-library entities exercised: `std::exception`, `std::max_align_t`.
Local fixtures/data structures: `DestroyInReverseOrder`, `NonMovable`, `CountCopies`, `alignas`, `MaxAligned`, `ThrowOnConstruction`, `OverAligned`.

## Control Flow
This helper header defines fixture types only; neighboring tests include it to exercise deleter constraints, construction order, copy counting, over-alignment, non-movability, and exception rollback.

## Dependencies
Standard headers: `<cassert>`, `<cstddef>`, `<exception>`. Local test support: `"test_macros.h"`.

## Integration Points
This test integrates with the libc++ test suite by living under `sources/llvm-project/libcxx/test/std/utilities/memory/util.smartptr/util.smartptr.shared/util.smartptr.shared.create` and by using the filename suffix to select runtime, compile-pass, compile-fail, or verify behavior.
The local support headers provide portable assertions, allocator/deleter instrumentation, feature macros, or thread wrappers used across adjacent smart-pointer tests.
The observable contract feeds back into `<memory>` smart-pointer implementation details such as control-block lifetime, deleter storage, allocator use, owner ordering, and overload constraints.

## Risks
Exception paths must release raw pointers, deleters, allocator state, and partially constructed array elements exactly once.

## Test and Build Signals
Test kind: helper header. Runtime `assert` calls: 1. `static_assert` calls: 0. No local lit annotations were found. It participates in libc++ standard-version and feature-gating through `test_macros.h`.
