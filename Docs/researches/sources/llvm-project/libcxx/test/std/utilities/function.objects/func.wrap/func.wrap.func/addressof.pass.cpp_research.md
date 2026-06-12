# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/addressof.pass.cpp

## Purpose
Tests that `std::function` handles callables with hostile `operator&` overloads.

## Important APIs/Data Structures
`TrapAddressof` derives from `operator_hijacker` and defines `operator()`. The file constructs `std::function<int()>` from it.

## Control Flow
`main` assigns a temporary `TrapAddressof` into `std::function`, invokes it, and asserts the result is `1`.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, `"operator_hijacker.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This checks that libc++ uses `std::addressof` or equivalent internals when managing stored callables.

## Risks
Using plain `&callable` internally can trigger hostile overloads and break storage, target access, or destruction paths.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
