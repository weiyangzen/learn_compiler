# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.require/bullet_4_5_6.pass.cpp

## Purpose

This test validates `std::__invoke` behavior for INVOKE bullets 4, 5, and 6, covering pointers to member objects. It ensures the selected member object is returned with the correct reference and cv qualification for direct objects, reference wrappers, and dereferenceable objects.

## Important APIs/Data Structures

`TestMemberObject<Tp>` provides a single data member named `object`. `TestCase<ObjectType>` builds member-object pointers with unqualified, const, volatile, and const volatile object types, then checks the result type and address returned by `std::__invoke`.

The test uses helper types from `invoke_helpers.h`, including `ArgType`, `DerivedFromType`, `DerefToType`, `DerefPropType`, `C_`, `makeConst`, `makeVolatile`, and `makeCV`.

## Control Flow

For each `ObjectType`, `TestCase::doTest()` creates base, derived, pointer, dereferenceable, and reference-wrapper call objects. It dispatches member-object pointers through three paths: full cv propagation for object-like call expressions, cv propagation for pointer/reference-wrapper paths, and no propagation for a dereference helper designed to test bullet 6 behavior.

`runTest` uses `static_assert` to verify the exact `decltype(std::__invoke(...))` and then asserts that the returned reference points to the expected member object. `main` runs the matrix for `ArgType`, const, volatile, const volatile, and pointer member object types.

## Dependencies

The file includes `<functional>`, `<cassert>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `invoke_helpers.h`. It is marked `XFAIL: c++03` due to known `__invoke` limitations in that mode.

## Integration Points

This is core coverage for libc++ `std::__invoke` member-object semantics, which feed public invoke behavior and all facilities built on invocation traits. It complements `bullet_1_2_3.pass.cpp`, which covers member functions.

## Risks

The most important risk is incorrect cv/ref propagation in the return type. A member-object invocation can appear to work at runtime while returning a less-qualified or wrong value category type, so the `decltype` assertions are essential. Reference-wrapper and dereferenceable helper behavior also distinguishes the standard bullets and can regress independently.

## Test/Build Signals

Passing requires successful compilation of all `decltype` assertions and runtime address assertions. C++03 is expected to fail under the lit XFAIL; in supported modes, failures identify wrong return type propagation or incorrect member address selection.
