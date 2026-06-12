# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/path/preferred_separator.cc

## Purpose
- This file is a focused libstdc++ filesystem TS conformance test for `std::experimental::filesystem::path` preferred_separator.cc behavior, using `preferred_separator` as the specific regression or API scenario under test.

## Important APIs/Data Structures
- Primary library surface: `experimental::filesystem::path::value_type`, `experimental::filesystem::path::preferred_separator`.
- Local test entrypoints are `test01, main`; they partition the scenario into small independent assertions.

## Control Flow
- The runtime flow is concentrated in `test01`, with `main` acting only as a thin harness entrypoint.

## Dependencies
- Direct header dependencies are `<experimental/filesystem>`.
- Filesystem cases depend on the Filesystem TS configuration and often require explicit TS linkage flags because they test the pre-standard experimental namespace.

## Integration Points
- The test anchors the experimental filesystem TS implementation against standard wording and platform-specific path parsing rules, especially where POSIX and Windows semantics diverge.

## Risks
- Filesystem expectations are sensitive to platform path grammar, character encoding, and TS-to-standard transition details, so even small parser changes can regress these targeted checks.

## Test/Build Signals
- DejaGnu directives: `// { dg-options "-O0 -lstdc++fs -std=gnu++11" }`, `// { dg-do link { target c++11 } }`, `// { dg-require-filesystem-ts "" }`.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
