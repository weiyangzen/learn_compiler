# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CMakeLists.txt

## Purpose
This CMake file defines the clangd unit-test target, generated completion-model test source, optional remote/XPC test integration, include directories, linked libraries, and lit site configuration.

## Important APIs/Data Structures
Key CMake constructs include `LLVM_LINK_COMPONENTS`, standalone-build `add_subdirectory()` hooks for `LLVMTestingAnnotations` and `LLVMTestingSupport`, `REMOTE_TEST_SOURCES`, `gen_decision_forest()`, `add_custom_target(ClangdUnitTests)`, `add_unittest(ClangdUnitTests ClangdTests ...)`, `target_include_directories()`, `clang_target_link_libraries()`, `target_link_libraries()`, optional `add_subdirectory(xpc)`, and `configure_lit_site_cfg()`.

## Control Flow
CMake first declares LLVM components and ensures testing support libraries exist for standalone clang builds. If remote index support is enabled, it adds generated proto include paths, protobuf RTTI definitions, and remote marshalling tests. It includes the completion model generator, creates the unittest target, enumerates all clangd test sources and tweak/support subtests, adds generated decision-forest runtime code and optional remote tests, then links Clang, LLVM testing, clangd, clang-tidy, include-cleaner, and remote libraries as needed.

## Dependencies
The target depends on LLVM support/target/frontend components, Clang AST/Basic/Format/Frontend/Index/Lex/Sema/Serialization/Tooling libraries, `clangDaemon`, `clangIncludeCleaner`, `clangTesting`, `clangTidy`, `clangTidyUtils`, `clangdSupport`, `LLVMTestingAnnotations`, and `LLVMTestingSupport`. Optional dependencies include protobuf-backed remote index libraries and XPC test subdirectories.

## Integration Points
This file is the build-system integration point for all clangd unit tests, including the listed source files in this work item. It also wires generated decision-forest runtime test code and lit test configuration into the build tree.

## Risks
Missing a new test source here excludes it from the unit-test binary. Optional feature guards must match the corresponding compiled libraries; remote or XPC sources linked without their dependencies would break builds. Generated completion-model paths must be available in the binary directory and included before compilation.

## Test/Build Signals
Successful configuration and build of the `ClangdTests` executable validates this file. Runtime validation comes from running the `ClangdUnitTests` target or lit configuration that discovers and executes the clangd unit-test binary.
