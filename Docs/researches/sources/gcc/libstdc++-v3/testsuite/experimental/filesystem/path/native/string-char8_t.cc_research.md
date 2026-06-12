# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/path/native/string-char8_t.cc

## Purpose
- This file is a focused libstdc++ filesystem TS conformance test for `std::experimental::filesystem::path` native behavior, using `string-char8_t` as the specific regression or API scenario under test.

## Important APIs/Data Structures
- Primary library surface: `experimental::filesystem`, `basic_string`, `path::value_type`, `VERIFY`.
- Local test entrypoints are `test01, test02, main`; they partition the scenario into small independent assertions.
- Local support types or aliases include `string_type`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.

## Control Flow
- Control starts in `test01` and proceeds through `test02` before `main` dispatches them in source order.

## Dependencies
- Direct header dependencies are `<experimental/filesystem>`, `<string>`, `<testsuite_hooks.h>`.
- The file depends on the libstdc++ testsuite harness via `testsuite_hooks.h`, mainly for `VERIFY` and consistent failure reporting.
- Filesystem cases depend on the Filesystem TS configuration and often require explicit TS linkage flags because they test the pre-standard experimental namespace.

## Integration Points
- The test anchors the experimental filesystem TS implementation against standard wording and platform-specific path parsing rules, especially where POSIX and Windows semantics diverge.
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- Filesystem expectations are sensitive to platform path grammar, character encoding, and TS-to-standard transition details, so even small parser changes can regress these targeted checks.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-options "-lstdc++fs -fchar8_t" }`, `// { dg-do run { target c++11 } }`, `// { dg-require-filesystem-ts "" }`.
- The file contains 14 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
