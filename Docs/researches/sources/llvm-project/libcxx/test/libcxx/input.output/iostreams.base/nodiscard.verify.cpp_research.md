# Research: sources/llvm-project/libcxx/test/libcxx/input.output/iostreams.base/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` diagnostics for the `iostreams.base` libc++ APIs by intentionally discarding observer or operation return values.

## Important APIs and Data Structures
- Headers/imports: `<cwchar>`, `<ios>`, `"test_macros.h"`.
- Local declarations: `void test() {`; `class test_stream : public std::ios {`.
- Representative tested expressions: `class test_stream : public std::ios {`; `std::ios_base& ref = stream;`; `std::ios_base::xalloc();`; `std::ios& ref = stream;`; `std::fpos<std::mbstate_t> pos;`; `pos + std::streamoff(0);`; `pos - std::streamoff(0);`; `std::iostream_category();`.
- Test support data structures/helpers come from `"test_macros.h"`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`; `class test_stream : public std::ios {`.
The annotated diagnostic examples include: `ref.flags(); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `ref.precision(); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `ref.width(); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `ref.getloc(); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
- Shared libc++ test helper: `"test_macros.h"`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.

## Test and Build Signals
- Source size: 82 lines; test kind: diagnostic verify test.
- Verify signal: 32 `expected-*` diagnostic annotation lines must match compiler output.
