# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/libcpp_module.cpp

## Purpose
Registers all libc++ custom clang-tidy checks into one plugin module.

## Important APIs/Data Structures
LibcxxTestModule::addCheckFactories and global ClangTidyModuleRegistry::Add<LibcxxTestModule> libcpp_module.

## Control Flow
When the plugin loads, the registry object exposes a module named libcpp-module; addCheckFactories maps check classes to libcpp-* check names.

## Dependencies
Depends on clang-tidy module registry APIs and all check headers in this directory.

## Integration Points
The cxx-tidy plugin built by CMake uses this file as the entry point for lit clang-tidy tests.

## Risks
A missing include or registration name mismatch makes a check unavailable even if its implementation compiles.

## Test/Build Signals
Build signal is successful module plugin linking; test signal is clang-tidy recognizing all libcpp-* checks.
