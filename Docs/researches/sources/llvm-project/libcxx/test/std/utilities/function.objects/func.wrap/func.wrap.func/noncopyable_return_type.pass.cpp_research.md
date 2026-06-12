# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/noncopyable_return_type.pass.cpp

## Purpose
Tests that `std::function` can wrap callables returning non-copyable objects when the language mode supports move-only returns.
Source synopsis/comment signals: `std::function that only differ in constness of the return type, with this`; `include/c++/v1/__functional/function.h:254:31: note: previous definition is here`; `<functional>`; `#include <functional>`; `Prevent warning on the `const NonCopyable()` function type.`.

## Important APIs/Data Structures
- Standard/library surface: `std::function`, `std::ref`.
- Local helper types: `NonCopyable`, `LargeLambda`.
- Local helper functions/templates: `test`, `const_test`, `NonCopyable`, `void_test`, `const_void_test`, `void`, `member_pointer_test`, `ctad_test`, `main`.

## Control Flow
The file is a runtime conformance test. It defines/uses entry points or helper functions such as `test`, `const_test`, `NonCopyable`, `void_test`, `const_void_test`, `void`, `member_pointer_test`, `ctad_test`. Compile-time checks are central: 16 `static_assert` statement(s) validate signatures, traits, deduction, or constraints before runtime. Runtime flow performs 9 `assert` check(s), usually after constructing the standard-library object under test and invoking or inspecting it. Lit annotations gate this flow: `UNSUPPORTED: c++03, c++11, c++14`; `XFAIL: msvc`.

## Dependencies
standard headers `<functional>`, `<cassert>`; libc++ test support headers `test_macros.h`.

## Integration Points
Integrates with libc++ `<functional>` `std::function` conformance coverage and nearby helper fixtures such as `function_types.h` where included.

## Risks
Language-mode gates are part of the contract; running under the wrong dialect can invert the intended pass/fail result.

## Test/Build Signals
lit treats this as a compile-and-run pass test. annotations: `UNSUPPORTED: c++03, c++11, c++14`; `XFAIL: msvc`. 9 runtime assertion(s). 16 compile-time assertion(s).
