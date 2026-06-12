# Research: sources/llvm-project/lldb/CMakeLists.txt

## Purpose
Top-level LLDB CMake entry point. It configures standalone or in-tree LLDB builds, discovers scripting support, adds major subdirectories, and completes Python/Lua binding packaging after the core targets are defined.

## Important APIs/Data Structures
- Options and cache variables include `LLDB_INCLUDE_TESTS`, Python install-relative paths, Lua install paths, and standalone C++ standard settings.
- Includes `LLDBStandalone`, `LLDBConfig`, `AddLLDB`, and `LLDBLayeringCheck`.
- Uses `finish_swig_python` and `finish_swig_lua` from binding CMake files after retrieving SWIG wrapper binary dirs.

## Control Flow
The file sets module paths, detects standalone builds, configures language support, adds bindings when enabled, handles cross-compilation host tools, adds TableGen/source/tools/docs/test subdirectories, checks plugin layering, finalizes binding packages, and adds distribution targets for standalone non-IDE builds.

## Dependencies
Depends on LLVM common CMake utilities, GNU install dirs, LLDB CMake modules, Python/Lua/SWIG discovery from config modules, and generated LLVM/Clang targets such as `intrinsics_gen`.

## Integration Points
This file is the root that connects LLDB libraries, tools, docs, tests, bindings, framework packaging, and install/distribution components.

## Risks
Cross-compilation requires explicit native LLVM/Clang paths. Python/Lua cache variables must be set manually when cross-compiling. Binding finalization depends on `swig_wrapper_python`, `swig_wrapper_lua`, `liblldb`, and related tool targets existing. In-tree and standalone paths differ.

## Test/Build Signals
A successful CMake configure and generation is the primary signal. Build signals include creation of `lldb`, `liblldb`, binding targets, TableGen outputs, and optional test/unittest subdirectories.
