# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/comparisons/transparent_three_way.compile.pass.cpp

## Purpose
Compile-only check that `std::compare_three_way` advertises transparency through a nested `is_transparent` member.

## Important APIs/Data Structures
The file defines a C++20 `Transparent` concept that requires `typename T::is_transparent`, then applies it to `std::compare_three_way`.

## Control Flow
The single static assertion performs concept satisfaction at compile time; there is no runtime path.

## Dependencies
Direct includes are `<functional>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This connects the three-way comparison function object to the same transparent-comparator convention used by heterogeneous lookup facilities.

## Risks
Omitting `is_transparent` would reduce generic interoperability even if comparisons themselves still work.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. The `.compile.pass.cpp` suffix indicates compile-only coverage; the static assertions are the main pass signal.
