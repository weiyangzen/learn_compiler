# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_invocable/value_ext.cc

## Purpose
This extension-oriented test reuses the `is_nothrow_invocable` value matrix while swapping in libstdc++ internal helpers or extension traits. Its job is to prove that the non-standard implementation entry points remain behaviorally aligned with the public trait tests.

## Important APIs/Data Structures
- Primary trait/API surface: `std::__is_nothrow_invocable`, `std::__invoke_result`, `std::is_convertible`.
- Preprocessor control points: `IS_NT_INVOCABLE_DEFINED`.
- Local types/data carriers under test: `struct ConvIsNothrow`, `struct ConvIsNothrow<void, T...> : std::true_type`.
- Local helper/control functions: `constexpr bool is_nt_invocable()`, `constexpr bool is_nt_invocable_conv(std::true_type)`, `constexpr bool is_nt_invocable_r()`.

## Control Flow
The translation unit sets up helper aliases or macros and then textually includes `value.cc`, so the real assertion matrix is delegated to a shared sibling file after this file selects the variant to test.

## Dependencies
- Headers: `type_traits`, `value.cc`.
- Build mode signals: `// { dg-do compile { target c++11 } }`.
- The test depends on libstdc++ implementation internals such as `std::__is_nothrow_invocable`, `std::__invoke_result`, not just public standard names.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_invocable`, so its outcome contributes to type-traits conformance coverage for that family.
- It is deliberately coupled to a sibling shared source file, so changes to the included value matrix affect multiple front-end test variants at once.
- Internal libstdc++ entry points such as `std::__is_nothrow_invocable`, `std::__invoke_result` make this an implementation-integration check in addition to a user-visible conformance test.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.
- Because internal libstdc++ entry points are named directly, internal renaming or encapsulation changes would require synchronized test maintenance.

## Test/Build Signals
- `// { dg-do compile { target c++11 } }`
