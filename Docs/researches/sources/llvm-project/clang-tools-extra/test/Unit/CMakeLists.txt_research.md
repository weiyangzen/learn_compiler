# Research: sources/llvm-project/clang-tools-extra/test/Unit/CMakeLists.txt

## Purpose
Configures the clang-doc unit-test lit suite under clang-tools-extra.

## Important APIs/Data Structures
Uses `configure_lit_site_cfg` and `add_lit_testsuite` with `ARGS --filter=ClangDocTests`.

## Control Flow
Generates the Unit lit site config from the template, then registers `check-clang-doc-unit` as an excluded-from-check-all suite depending on `ClangDocTests`.

## Dependencies
Depends on lit configuration variables from the parent tree and the `ClangDocTests` gtest binary.

## Integration Points
Connects GoogleTest-based clang-doc unit tests to LLVM lit so they can be invoked consistently with the rest of clang-tools-extra.

## Risks
If the configured object directory or test executable naming changes, lit discovery may silently miss tests.

## Test/Build Signals
The build/test signal is `check-clang-doc-unit` running `ClangDocTests` through lit.
