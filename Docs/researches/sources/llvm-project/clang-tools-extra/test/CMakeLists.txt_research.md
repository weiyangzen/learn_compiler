# Research: sources/llvm-project/clang-tools-extra/test/CMakeLists.txt

## Purpose
Configures the top-level clang-tools-extra lit test suite and shared test dependencies.

## Important APIs/Data Structures
Uses `configure_lit_site_cfg`, `llvm_canonicalize_cmake_booleans`, `llvm_add_library`, `add_lit_testsuite`, `add_lit_testsuites`, and `add_subdirectory`.

## Control Flow
Sets source/binary roots, canonicalizes build booleans, configures lit site config, constructs `CLANG_TOOLS_TEST_DEPS`, conditionally builds the clang-tidy test plugin, registers `check-clang-extra`, and adds clang-doc and Unit subdirectories.

## Dependencies
Depends on LLVM lit infrastructure, FileCheck/count/not/split-file utilities, Clang tools under test, clang resource headers, and optional plugin support.

## Integration Points
This is the entry point that makes tests for clang-apply-replacements, clang-change-namespace, clang-doc, modularize, pp-trace, and unit tests available to CMake/Ninja.

## Risks
Dependency omissions can produce lit failures from missing binaries rather than test logic. Stand-alone Clang builds are explicitly unsupported by the file comments.

## Test/Build Signals
Primary signals are generated `lit.site.cfg.py`, available `check-clang-extra`, and successful target dependency graph creation.
