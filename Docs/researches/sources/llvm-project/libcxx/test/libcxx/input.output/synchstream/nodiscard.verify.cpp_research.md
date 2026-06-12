# Research: sources/llvm-project/libcxx/test/libcxx/input.output/synchstream/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` diagnostics for the `synchstream` libc++ APIs by intentionally discarding observer or operation return values.

## Important APIs and Data Structures
- Headers/imports: `<sstream>`, `<syncstream>`, `"test_macros.h"`.
- Local declarations: `void test() {`.
- Representative tested expressions: `std::basic_syncbuf<char> sb;`; `std::basic_ostringstream<char> os;`; `std::basic_osyncstream<char> stream{os};`.
- Test support data structures/helpers come from `"test_macros.h"`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`.
The annotated diagnostic examples include: `// expected-warning@+1 {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
- Lit directive: `REQUIRES: std-at-least-c++20`
- Lit directive: `UNSUPPORTED: no-localization`
- Lit directive: `UNSUPPORTED: libcpp-has-no-experimental-syncstream`
- Shared libc++ test helper: `"test_macros.h"`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.

## Test and Build Signals
- Source size: 41 lines; test kind: diagnostic verify test.
- Active lit metadata: `REQUIRES: std-at-least-c++20`; `UNSUPPORTED: no-localization`; `UNSUPPORTED: libcpp-has-no-experimental-syncstream`.
- Verify signal: 4 `expected-*` diagnostic annotation lines must match compiler output.
