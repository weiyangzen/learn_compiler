# Research: sources/llvm-project/libcxx/test/libcxx/input.output/iostream.format/print.fun/nonnull.verify.cpp

## Purpose
Verifies Clang/libc++ nullability diagnostics for `<print>` functions that require non-null C `FILE*` arguments.

## Important APIs and Data Structures
- Headers/imports: `<print>`.
- Representative tested expressions: `std::print(nullptr, ""); // expected-warning {{null passed}}`; `std::println(nullptr, ""); // expected-warning {{null passed}}`; `std::println(nullptr); // expected-warning {{null passed}}`; `std::vprint_unicode(nullptr, "", std::make_format_args()); // expected-warning {{null passed}}`; `std::vprint_nonunicode(nullptr, "", std::make_format_args()); // expected-warning {{null passed}}`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
The annotated diagnostic examples include: `std::print(nullptr, ""); // expected-warning {{null passed}}`; `std::println(nullptr, ""); // expected-warning {{null passed}}`; `std::println(nullptr); // expected-warning {{null passed}}`; `std::vprint_unicode(nullptr, "", std::make_format_args()); // expected-warning {{null passed}}`.

## Dependencies
- Lit directive: `UNSUPPORTED: libcpp-has-no-unicode`
- Lit directive: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.
- Unicode and `<print>` tests depend on C++23 support, libc++ Unicode support, formatting availability, and sometimes filesystem or RTTI support.

## Test and Build Signals
- Source size: 23 lines; test kind: diagnostic verify test.
- Active lit metadata: `UNSUPPORTED: libcpp-has-no-unicode`; `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`.
- Verify signal: 5 `expected-*` diagnostic annotation lines must match compiler output.
