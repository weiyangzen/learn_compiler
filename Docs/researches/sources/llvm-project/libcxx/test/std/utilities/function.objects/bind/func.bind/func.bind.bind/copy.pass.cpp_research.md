# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/bind/func.bind/func.bind.bind/copy.pass.cpp

## Purpose
Regression test for PR16385: copied bind expressions containing `std::function` targets should remain callable.

## Important APIs and Data Structures
Defines `_pow(float, float)` and stores it in `std::function<float(float, float)>`; then binds both arguments to produce a nullary bind expression.

## Control Flow
`main` creates `task = std::bind(fnc, 2.f, 4.f)`, copy-constructs `task2`, and asserts both calls return `16`.

## Dependencies
Depends on `<functional>`, `<cmath>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Covers copying of `std::bind` closure objects that store `std::function`, which interacts with type erasure and callable object ownership.

## Risks
The file is also sensitive to sanitizer/ABI issues around weak symbols for `bad_function_call`; it is explicitly unsupported under ASan for that reason.

## Test and Build Signals
Unsupported in C++03 and ASan. Passing is a runtime assertion that both original and copied bind closures invoke the stored function correctly.
