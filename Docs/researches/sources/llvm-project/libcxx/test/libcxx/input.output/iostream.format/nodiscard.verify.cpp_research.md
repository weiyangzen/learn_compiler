# Research: sources/llvm-project/libcxx/test/libcxx/input.output/iostream.format/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` diagnostics for the `iostream.format` libc++ APIs by intentionally discarding observer or operation return values.

## Important APIs and Data Structures
- Headers/imports: `<iostream>`.
- Local declarations: `void test() {`; `struct testbuf : public std::basic_streambuf<char> {`.
- Representative tested expressions: `struct testbuf : public std::basic_streambuf<char> {`; `std::basic_istream<char> stream(&sbuf);`; `std::basic_ostream<char> stream(&sbuf);`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`; `struct testbuf : public std::basic_streambuf<char> {`.
The annotated diagnostic examples include: `// expected-warning@+1 {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
- No explicit lit feature gates or quoted libc++ test helper headers are present in this file.

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.

## Test and Build Signals
- Source size: 43 lines; test kind: diagnostic verify test.
- Verify signal: 3 `expected-*` diagnostic annotation lines must match compiler output.
