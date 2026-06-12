# Research: sources/llvm-project/libcxx/test/libcxx/input.output/string.streams/traits_mismatch.verify.cpp

## Purpose
Verifies that `string.streams` stream or buffer templates reject mismatched `CharT` and `traits_type::char_type` combinations at compile time.

## Important APIs and Data Structures
- Headers/imports: `<sstream>`.
- Representative tested expressions: `std::basic_stringbuf<char, std::char_traits<wchar_t> > sb;`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
The annotated diagnostic examples include: `// expected-error-re@*:* {{static assertion failed{{.*}}traits_type::char_type must be the same type as CharT}}`; `// expected-error@*:* 5 {{only virtual member functions can be marked 'override'}}`.

## Dependencies
- Lit directive: `UNSUPPORTED: no-wide-characters`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.

## Test and Build Signals
- Source size: 25 lines; test kind: diagnostic verify test.
- Active lit metadata: `UNSUPPORTED: no-wide-characters`.
- Verify signal: 3 `expected-*` diagnostic annotation lines must match compiler output.
