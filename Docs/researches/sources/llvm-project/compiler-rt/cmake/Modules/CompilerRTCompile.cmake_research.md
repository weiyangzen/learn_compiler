# Research: sources/llvm-project/compiler-rt/cmake/Modules/CompilerRTCompile.cmake

## Purpose
This module centralizes custom compilation steps used by compiler-rt tests and sanitizer test artifacts. It adapts configured compiler flags into invocations of `COMPILER_RT_TEST_COMPILER` or `COMPILER_RT_TEST_CXX_COMPILER`, producing object files through `add_custom_command` rather than normal CMake library targets.

## Important APIs/Data Structures
The main APIs are `translate_msvc_cflags(out_flags msvc_flags)`, `sanitizer_test_compile(obj_list source arch ...)`, `clang_compile(object_file source ...)`, and `clang_compiler_add_cxx_check()`. Parsed argument groups include `CFLAGS`, `DEPS`, `COMPILE_DEPS`, and `KIND`. The important variables are `COMPILER_RT_STANDALONE_BUILD`, `COMPILER_RT_TEST_STANDALONE_BUILD_LIBS`, `COMPILER_RT_TEST_COMPILER`, `COMPILER_RT_TEST_CXX_COMPILER`, `CMAKE_CXX_STANDARD`, `OSX_SYSROOT_FLAG`, and `compiler-rt-headers`.

## Control Flow
`sanitizer_test_compile` computes an architecture-specific output object path, asks `get_target_flags_for_arch` for target flags, merges dependencies, and delegates to `clang_compile`. `clang_compile` resolves the source path, selects C or C++ test compiler by extension, imports global flags only in standalone builds, translates MSVC flags when needed, appends C++ standard flags for C++ sources, adds `-ObjC` for Objective-C inputs, and emits an `add_custom_command`.

## Dependencies
This file depends on helper functions from `config-ix.cmake` or included utility modules, especially `get_target_flags_for_arch`. Build graph dependencies include `clang` for in-tree builds, `compiler-rt-headers`, optional `CompilerRTUnitTestCheckCxx`, and user-provided compile dependencies.

## Integration Points
Sanitizer and compiler-rt test CMake files call `sanitizer_test_compile` when assembling per-architecture test objects. Darwin builds also use `clang_compiler_add_cxx_check` to fail early when just-built Clang cannot find C++ headers.

## Risks
Flag translation on MSVC is intentionally lossy and only preserves definitions, undefinitions, and common optimization flags. Missing C++ standard propagation would break headers using C++17 constructs, so the explicit `-std=c++17` fallback is important. Custom commands bypass normal CMake language rules, making quoting and list expansion sensitive.

## Test/Build Signals
Build signals are generated object files, the `CompilerRTUnitTestCheckCxx` target on Apple, and dependency edges to `compiler-rt-headers` and `clang`. Failures usually show up as custom command compile errors rather than target-level CMake compile failures.
