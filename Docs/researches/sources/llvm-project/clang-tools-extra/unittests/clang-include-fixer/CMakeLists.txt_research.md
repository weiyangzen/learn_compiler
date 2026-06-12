# Research: sources/llvm-project/clang-tools-extra/unittests/clang-include-fixer/CMakeLists.txt

## Purpose

This build file defines the clang-include-fixer unit test target. It wires source include paths, LLVM components, Clang libraries, the `clangIncludeFixer` and `findAllSymbols` libraries, and the nested `find-all-symbols` unittest directory.

## Important APIs and Data Structures

- `LLVM_LINK_COMPONENTS` is set to `support`.
- `INCLUDE_FIXER_SOURCE_DIR` resolves the production `clang-include-fixer` directory.
- `add_extra_unittest(ClangIncludeFixerTests ...)` builds `IncludeFixerTest.cpp` and `FuzzySymbolIndexTests.cpp`.
- `clang_target_link_libraries` supplies Clang libraries such as `clangBasic`, `clangFormat`, `clangFrontend`, `clangRewrite`, `clangSerialization`, `clangTooling`, and `clangToolingCore`.
- `target_link_libraries` links `clangIncludeFixer` and `findAllSymbols`.
- `add_subdirectory(find-all-symbols)` enables the subtarget.

## Control Flow

CMake first sets link components, calculates and adds include directories, declares the `ClangIncludeFixerTests` executable through LLVM's unittest helper, links Clang and tool-specific libraries, then descends into the `find-all-symbols` test directory.

## Dependencies

The target depends on LLVM support, Clang tooling/rewriter/format/frontend libraries, production include-fixer sources, the `findAllSymbols` library, and Clang's unittest tooling headers via `${CLANG_SOURCE_DIR}`.

## Integration Points

This file is the build integration point for `IncludeFixerTest.cpp` and `FuzzySymbolIndexTests.cpp`. It also exposes the nested symbol discovery tests by adding `find-all-symbols` to the unit test build.

## Risks

Library or include-directory drift can break tests without touching test source. The comment notes reliance on `clang/unittests/Tooling/RewriterTestContext.h`, so include path changes in Clang's source tree can affect this target. The lowercase `support` component differs from many LLVM files' `Support` spelling but is what this file specifies.

## Test and Build Signals

Successful configuration should create `ClangIncludeFixerTests` and include the `find-all-symbols` subdirectory. Successful build signals all declared libraries and headers are available for include-fixer unit tests.
