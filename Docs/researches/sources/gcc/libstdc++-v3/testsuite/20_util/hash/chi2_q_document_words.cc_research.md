# Research: sources/gcc/libstdc++-v3/testsuite/20_util/hash/chi2_q_document_words.cc

## Purpose
This runtime test covers `std::hash` specializations and hash-quality regression coverage. The file-specific emphasis is runtime behavior validated with libstdc++ testsuite hooks, using only the scenarios encoded directly in `chi2_q_document_words.cc`.

## Important APIs/Data Structures
- Primary standard entities: `string`, `ifstream`, `vector`, `istream_iterator`, `sort`, `unique`
- Feature-test macros: none identified in the file body.
- Local helper types: none identified in the file body.
- Top-level helper functions: `test_document_words`
- Direct includes: `chi2_quality.h`

## Control Flow
Execution is organized around helper functions such as `test_document_words`. `main` invokes those helpers, and each helper isolates one scenario before checking the result with either `VERIFY` or ordinary return-based success.

## Dependencies
- Headers used directly: `chi2_quality.h`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments, the local `chi2_quality.h` helper for statistical hash checks

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that the runtime scenarios are handcrafted and may not span all cv/ref, exception, or allocator interactions for the facility.

## Test/Build Signals
- DejaGNU directives: `// { dg-do run { target { c++11 && { ! simulator } } } }`; `// { dg-additional-files "thirty_years_among_the_dead_preproc.txt" }`
- Static assertions: `0`.
- Runtime VERIFY checks: `4`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `2`; includes detected: `1`.
