# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/path/construct/copy.cc

## Purpose
- This file is a focused libstdc++ filesystem TS conformance test for `std::experimental::filesystem::path` construct behavior, using `copy` as the specific regression or API scenario under test.

## Important APIs/Data Structures
- Primary library surface: `experimental::filesystem::path`, `__gnu_test::test_paths`, `__gnu_test::compare_paths`, `move`.
- Local test entrypoints are `test01, test02, main`; they partition the scenario into small independent assertions.

## Control Flow
- Control starts in `test01` and proceeds through `test02` before `main` dispatches them in source order.
- The core checks iterate over small tables of inputs, which lets one function cover several path spellings, addresses, allocators, or buffer shapes without extra harness machinery.

## Dependencies
- Direct header dependencies are `<experimental/filesystem>`, `<testsuite_fs.h>`.
- It also pulls in testsuite helper data such as custom allocators or canned filesystem path samples to avoid duplicating support logic in each test.
- Filesystem cases depend on the Filesystem TS configuration and often require explicit TS linkage flags because they test the pre-standard experimental namespace.

## Integration Points
- The test anchors the experimental filesystem TS implementation against standard wording and platform-specific path parsing rules, especially where POSIX and Windows semantics diverge.
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- Filesystem expectations are sensitive to platform path grammar, character encoding, and TS-to-standard transition details, so even small parser changes can regress these targeted checks.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }`, `// { dg-do run { target c++11 } }`, `// { dg-require-filesystem-ts "" }`.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
