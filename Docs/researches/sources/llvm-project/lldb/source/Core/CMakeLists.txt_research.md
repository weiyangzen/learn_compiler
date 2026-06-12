# Research: sources/llvm-project/lldb/source/Core/CMakeLists.txt

## Purpose
Defines the `lldbCore` library target, generated core property artifacts, optional curses linkage, safe autoload path generation, and target dependencies/properties.

## Important APIs/Data Structures
Uses `lldb_tablegen` to generate `CoreProperties.inc`, `CorePropertiesEnum.inc`, and `CoreProperties.json`. Uses `add_lldb_library(lldbCore NO_PLUGIN_DEPENDENCIES ...)` to list core source files, include dirs, dependencies, LLVM components, LLDB libraries, and Clang libraries. Configures `SafeAutoloadPaths.inc` from `LLDB_SAFE_AUTO_LOAD_PATHS`.

## Control Flow
CMake initializes optional curses/libedit variables, appends curses/panel/gpm libraries when enabled, declares the `lldbCore` target, transforms semicolon-separated safe autoload paths into C string entries, runs `configure_file`, adds TableGen dependencies, sets debug-build link-interface multiplicity, and adds curses include directories when needed.

## Dependencies
Depends on LLDB CMake helper macros, LLVM/Clang TableGen targets, `CoreProperties.td`, `SafeAutoloadPaths.inc.in`, LLDB component libraries, LLVM Support/Demangle/TargetParser/Telemetry components, and optional curses libraries.

## Integration Points
This is the build integration point for the core files in this work item: `Address.cpp`, `AddressRange.cpp`, `AddressRangeListImpl.cpp`, `AddressResolver.cpp`, and `AddressResolverFileLine.cpp`. Downstream LLDB libraries link against `lldbCore`.

## Risks
Adding/removing core source files requires keeping this list synchronized. Optional curses handling differs for static builds because of `gpm`. Safe autoload path escaping must preserve backslashes correctly. `LINK_INTERFACE_MULTIPLICITY 5` indicates layering debt and can hide circular dependency pressure.

## Test/Build Signals
Primary signals are CMake configure success, successful TableGen generation, configured `SafeAutoloadPaths.inc`, and successful build/link of `lldbCore` with and without `LLDB_ENABLE_CURSES`.
