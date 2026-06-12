# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.require/bullet_1_2_3.pass.cpp

## Purpose

This test validates `std::__invoke` behavior for INVOKE bullets 1, 2, and 3, covering pointers to member functions. It checks direct object calls, `std::reference_wrapper` unwrapping, and dereferenceable call objects.

## Important APIs/Data Structures

`MemFun03` defines a large C++03-compatible matrix of member functions with cv qualifiers, arities zero through three, and varargs forms. `MemFun11` adds reference-qualified overloads for C++11 and later. `TestCaseImp` dispatches each member pointer across object, derived object, pointer, dereference-wrapper, and reference-wrapper call objects.

The test relies heavily on `invoke_helpers.h` types such as `MethodID`, `ArgType`, `BasicTest`, `Caster`, `DerivedFromType`, `DerefToType`, `DerefPropType`, and qualifier tags like `Q_None`, `Q_Const`, `Q_Volatile`, and `Q_CV`.

## Control Flow

Each `TestCase` instantiation creates representative call objects, dispatches based on cv qualification, and delegates actual invocation checks to `BasicTest`. `main` enumerates member-function signatures for C++03-compatible cv/varargs cases and, in C++11 and later, lvalue- and rvalue-qualified overloads.

Additional C++11-plus tests verify that custom reference-wrapper-like types derived from a wrapper are handled correctly, and that nested `std::reference_wrapper<std::reference_wrapper<int>>` invocation works. Some helper tests are also `static_assert`ed in newer language modes.

## Dependencies

The file includes `<functional>`, `<cassert>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `invoke_helpers.h`. It has no C++ standard lit restriction, but many sections are guarded by `TEST_STD_VER >= 11`, `> 11`, or `> 17`.

## Integration Points

This is core conformance coverage for libc++'s private `std::__invoke`, which underpins `std::invoke`, `std::function`, binders, ranges, and many traits. It specifically protects pointer-to-member-function dispatch across cv/ref qualifiers and wrapper categories.

## Risks

The macro-generated overload matrix is broad but difficult to audit manually. Changes in helper types can affect many cases at once. Ref-qualified overloads and reference-wrapper unwrapping are subtle: a regression may compile but choose the wrong overload or forward with the wrong value category.

## Test/Build Signals

Passing requires all generated invocations to compile, call the expected member function, and satisfy runtime assertions. Newer modes additionally require constexpr `static_assert` success for selected reference-wrapper scenarios.
