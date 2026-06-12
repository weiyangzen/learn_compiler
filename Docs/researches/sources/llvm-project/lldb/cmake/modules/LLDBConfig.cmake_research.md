# Research: sources/llvm-project/lldb/cmake/modules/LLDBConfig.cmake

## Purpose
Central LLDB configure module. It defines source/build roots, optional feature discovery, LLDB build options, framework settings, Python policy, compiler warning tweaks, version values, include/install rules, platform libraries, threading, server capability flags, and generated config header setup.

## Important APIs/Data Structures
- Macro `add_optional_dependency(variable description package found ...)` implements Auto/On/Off feature discovery.
- Options include scripting, framework, protocol servers, dynamic script interpreters, system debugserver, strip/dSYM behavior, MTE testing, Python home embedding, and Python limited API.
- Variables include LLDB roots, version fields, `CLANG_RESOURCE_DIR`, `LLDB_CAN_USE_*`, and `LLDB_BUILD_LLDBRPC`.

## Control Flow
The file rejects in-source builds, discovers optional dependencies, configures framework-related cache and cleanup target, validates dynamic interpreter/export-symbol settings, probes libedit and system features, configures Python behavior or interpreter-only fallback, sets include paths and compiler warnings, installs headers, finds Apple frameworks and threads, determines server availability, handles RPC cross-compile settings, and includes `LLDBGenerateConfig`.

## Dependencies
Depends on CMake check modules, custom find modules, LLVM/Clang CMake helpers, Python/SWIG/Lua/etc. packages, and platform system libraries.

## Integration Points
Included by top-level `lldb/CMakeLists.txt` before most subdirectories. Its variables guide library/tool compilation, binding packaging, framework creation, generated config headers, and test availability.

## Risks
Feature defaults in Auto mode depend on host packages, making builds vary by machine. Python limited ABI has version/SWIG constraints. Framework builds are Apple-only. Distribution component cleanup depends on feature decisions after cache preload. Cross-compile RPC/debugserver paths need host tool setup.

## Test/Build Signals
Signals include configure-time status lines for optional features, generated `include/lldb/Host/Config.h`, successful header install target generation, and correct availability of lldb-server/debugserver/RPC targets for the platform.
