# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/CMakeLists.txt

## Purpose

This build file defines the aggregate clang-tidy unit test target. It lists clang-tidy unittest sources, sets include paths for production clang-tidy and include-cleaner headers, handles standalone build support, and links the required Clang, LLVM testing, clang-tidy module, and utility libraries.

## Important APIs and Data Structures

- `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP` and `Support`.
- Standalone builds may add `LLVMTestingSupport`.
- `CLANG_LINT_SOURCE_DIR` resolves the production `clang-tidy` directory.
- `add_extra_unittest(ClangTidyTests ...)` lists test source files, including the listed files in this work item.
- `clang_target_link_libraries` links Clang libraries such as AST, ASTMatchers, Basic, Frontend, Lex, Serialization, Tooling, ToolingCore, Transformer, and IncludeCleaner.
- `target_link_libraries` links clang-tidy core, modules, utils, and LLVM testing libraries.
- A conditional branch links `clangTidyCustomModule` when query-based custom checks are enabled.

## Control Flow

CMake sets link components, optionally prepares testing support for standalone builds, adds include directories, declares the `ClangTidyTests` executable with many source files, links Clang libraries, links clang-tidy libraries, then conditionally links the custom module.

## Dependencies

The target depends on Clang frontend/tooling/AST infrastructure, clang-tidy core and module libraries, include-cleaner, transformer support, and LLVM testing support/annotations.

## Integration Points

This file is the build hub for clang-tidy's unit tests. It integrates utility tests such as `AddConstTest.cpp`, option and diagnostic tests, glob matching, and other module tests into one executable.

## Risks

Adding a test source without its module library can produce link errors. Include path ordering matters because this file explicitly adds include-cleaner headers `BEFORE`. Optional custom-check support must stay conditional to avoid linking unavailable targets.

## Test and Build Signals

Successful build creates `ClangTidyTests`. Passing tests from this target signal that clang-tidy utilities, options, diagnostics, modules, and test harness behavior are coherent with the linked production libraries.
