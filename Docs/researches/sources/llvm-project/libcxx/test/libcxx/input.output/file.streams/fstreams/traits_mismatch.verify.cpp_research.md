# Research: sources/llvm-project/libcxx/test/libcxx/input.output/file.streams/fstreams/traits_mismatch.verify.cpp

## Purpose
Verifies that `fstreams` stream or buffer templates reject mismatched `CharT` and `traits_type::char_type` combinations at compile time.

## Important APIs and Data Structures
- Headers/imports: `<fstream>`.
- Representative tested expressions: `std::basic_fstream<char, std::char_traits<wchar_t> > f;`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
The annotated diagnostic examples include: `// expected-error-re@*:* {{static assertion failed{{.*}}traits_type::char_type must be the same type as CharT}}`; `// expected-error@*:* 12 {{only virtual member functions can be marked 'override'}}`; `// expected-error@*:* 0-1 {{exception specification of overriding function is more lax than base version}}`.

## Dependencies
- Lit directive: `UNSUPPORTED: no-wide-characters`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.

## Test and Build Signals
- Source size: 29 lines; test kind: diagnostic verify test.
- Active lit metadata: `UNSUPPORTED: no-wide-characters`.
- Verify signal: 4 `expected-*` diagnostic annotation lines must match compiler output.
