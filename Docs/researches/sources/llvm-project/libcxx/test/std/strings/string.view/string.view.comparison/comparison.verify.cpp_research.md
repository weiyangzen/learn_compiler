# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.comparison/comparison.verify.cpp

## Purpose
- Validates `basic_string_view` comparison operation `comparison`, including overload participation and ordering/equality results.

## Important APIs/Data Structures
- Documented contract comments include: `<string_view>`; `template<class charT, class traits>`; `constexpr auto operator<=>(basic_string_view<charT, traits> lhs, basic_string_view<charT, traits> rhs);`; `expected-error-re@string_view:* 15 {{static assertion failed{{.*}}return type is not a comparison category type}}`.
- Referenced standard APIs include `std::streamoff`, `std::streampos`, `std::mbstate_t`, `std::size_t`, `std::basic_string_view<CharT`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`.
- Local data structures/classes include `charT`, `traits`, `CharT`, `Ordering`.
- Local aliases or typedef targets include `char_type`, `int_type`, `off_type`, `pos_type`, `state_type`, `comparison_category`, `type`.
- Primary included interfaces are <string_view>, "test_macros.h".

## Control Flow
- Defines local helpers or entry points: `test`, `test_all_orders`, `test_all_types`.
- No runtime `main` is required; compile-only or verify-mode behavior is the control path.
- Verify-mode flow expects 4 annotated compiler diagnostic(s).

## Dependencies
- Direct includes: <string_view>, "test_macros.h".
- libc++ test helper dependencies: `test_macros.h`.
- Lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17.
- Test harness macros used: `TEST_HAS_NO_WIDE_CHARACTERS`.

## Integration Points
- Located under libc++ `test/std/strings`, so it integrates with the LLVM lit test runner and the libc++ standard-conformance matrix.
- Uses Clang verify annotations to lock in invalid-code diagnostics and overload/constraint rejection.
- Shares reusable libc++ test fixtures through helper headers rather than duplicating iterator, allocator, or range machinery.

## Risks
- Expected diagnostics are sensitive to overload-resolution and compiler diagnostic wording; annotation drift can fail the test without a library behavior change.
- Standard-version gates are semantic: changing dialect availability can alter whether this file should compile or run.
- `char8_t` behavior is tied to C++20 feature availability and must remain correctly gated.
- Wide-character behavior varies by platform and by libc feature availability.

## Test/Build Signals
- Build signal is successful verify-mode compilation with all `expected-*` diagnostics satisfied.
- Participation is controlled by lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17.
- Expected diagnostic annotations present: 4.
- Runtime success path ends with `return 0` from `main`.
