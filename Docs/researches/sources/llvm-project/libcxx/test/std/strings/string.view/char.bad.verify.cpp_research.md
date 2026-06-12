# Research: sources/llvm-project/libcxx/test/std/strings/string.view/char.bad.verify.cpp

## Purpose
- Negative compile test ensuring invalid `basic_string_view` character/traits combinations are diagnosed.

## Important APIs/Data Structures
- Documented contract comments include: `<string_view>`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string_view must not be an array}}`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string_view must be trivially copyable}}`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string_view must be trivially default constructible}}`.
- Referenced standard APIs include `std::is_array<C>::value`, `std::basic_string_view<C`, `std::is_trivially_copyable<NotTriviallyCopyable>::value`, `std::basic_string_view<NotTriviallyCopyable`, `std::is_trivially_default_constructible<NotTriviallyDefaultConstructible>::value`, `std::basic_string_view<NotTriviallyDefaultConstructible`, `std::is_standard_layout<NotStandardLayout>::value`, `std::basic_string_view<NotStandardLayout`.
- Local data structures/classes include `NotTriviallyCopyable`, `NotTriviallyDefaultConstructible`, `NotStandardLayout`.
- Primary included interfaces are <string>, <type_traits>, "../basic.string/test_traits.h".

## Control Flow
- Defines local helpers or entry points: `NotStandardLayout`, `main`.
- `main` invokes the local test helpers and returns zero after assertions and compile-time checks pass.
- Compile-time flow contains 4 `static_assert` checks for constexpr behavior, type identity, concepts, or constraints.
- Verify-mode flow expects 4 annotated compiler diagnostic(s).

## Dependencies
- Direct includes: <string>, <type_traits>, "../basic.string/test_traits.h".
- libc++ test helper dependencies: `../basic.string/test_traits.h`.
- Lit directives: UNSUPPORTED: !stdlib=libc++ && (c++03 || c++11 || c++14).

## Integration Points
- Located under libc++ `test/std/strings`, so it integrates with the LLVM lit test runner and the libc++ standard-conformance matrix.
- Uses Clang verify annotations to lock in invalid-code diagnostics and overload/constraint rejection.
- Also protects compile-time behavior through `static_assert`, which catches constexpr and type-trait regressions during compilation.
- Shares reusable libc++ test fixtures through helper headers rather than duplicating iterator, allocator, or range machinery.

## Risks
- Expected diagnostics are sensitive to overload-resolution and compiler diagnostic wording; annotation drift can fail the test without a library behavior change.
- Standard-version gates are semantic: changing dialect availability can alter whether this file should compile or run.
- Constexpr coverage means implementation changes must work during constant evaluation, not just at runtime.

## Test/Build Signals
- Build signal is successful verify-mode compilation with all `expected-*` diagnostics satisfied.
- Participation is controlled by lit directives: UNSUPPORTED: !stdlib=libc++ && (c++03 || c++11 || c++14).
- Compile-time assertions present: 4.
- Expected diagnostic annotations present: 4.
- Runtime success path ends with `return 0` from `main`.
