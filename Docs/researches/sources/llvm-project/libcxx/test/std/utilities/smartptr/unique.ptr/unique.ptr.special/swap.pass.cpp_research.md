# Research: sources/llvm-project/libcxx/test/std/utilities/smartptr/unique.ptr/unique.ptr.special/swap.pass.cpp

## Purpose
This file is a positive compile-and-run conformance test for `unique_ptr` non-member comparison/swap behavior. Its local focus is `swap`: unique_ptr.

## Important APIs and Data Structures
Primary exercised APIs are `std::unique_ptr`, `swap(`, `get_deleter(`, `get(`, `test(`, `operator==`, `std::swap`. Local/support data structures include `A`, `T`, `NonSwappableDeleter`. It includes `memory`, `cassert`, `test_macros.h`, `deleter_types.h`, so the test depends on both the public standard header surface and libc++ test helpers when present.

## Control Flow
Execution is organized around `test`, `main`. Compile-time assertions check overload participation, type properties, noexcept guarantees, or constexpr behavior before runtime assertions execute. Runtime `assert` calls validate observable state such as stored pointers, bit values, deleter state, exception paths, or comparison results. The same scenario is reused under constexpr evaluation where the standard version and test macros permit it.

## Dependencies
Standard dependencies: `memory`, `cassert`. Libc++ test dependencies: `test_macros.h`, `deleter_types.h`.

## Integration Points
The test integrates with libc++ deleter helper types to cover copy-only, non-copyable, reference, const-reference, and stateful deleter contracts.

## Risks
Ownership transfer bugs can leak, double-delete, or leave moved-from pointers/deleters in nonconforming states. Constexpr coverage can diverge from runtime coverage because allocation, exceptions, and compiler step limits require conditional branches.

## Test and Build Signals
Expected lit outcome is compile and run success. A passing build also proves the selected scenarios are valid in constant evaluation for C++23-and-later configurations. Runtime assertions are the primary behavioral signal.
