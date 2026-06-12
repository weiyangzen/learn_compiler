# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/CMakeLists.txt

## Purpose
This CMake file builds LLDB's Darwin/MacOSX platform plugin family and generates Darwin platform property definitions.

## Important APIs/data structures
It uses `lldb_tablegen` to produce `PlatformMacOSXProperties.inc`, `PlatformMacOSXPropertiesEnum.inc`, and `PlatformMacOSXProperties.json`. `PLUGIN_PLATFORM_MACOSX_SOURCES` contains shared Darwin and remote Apple platform sources. `PLUGIN_PLATFORM_MACOSX_DARWIN_ONLY_SOURCES` contains `PlatformAppleSimulator.cpp`. The final plugin target is `lldbPluginPlatformMacOSX`.

## Control flow
CMake generates property artifacts, builds the base source list, and conditionally includes simulator support only when `CMAKE_SYSTEM_NAME` matches `Darwin`. On Darwin, it adds the `objcxx` subdirectory, links `lldbPluginPlatformMacOSXObjCXX`, and includes simulator sources. On non-Darwin systems, simulator sources are marked optional instead of compiled into the plugin. The target links LLVM Support/TargetParser, LLDB core libraries, Darwin dynamic loader and Mach-O fileset plugins, POSIX platform support, optional ObjC support, and `clangBasic`.

## Dependencies
This build depends on generated property includes, LLDB platform/core/host/interpreter/symbol/target/utility libraries, Darwin dynamic-loader and object-container plugins, POSIX platform support, and Clang option definitions used by `PlatformDarwin.cpp`.

## Integration points
The parent platform CMake file includes this directory. The produced plugin covers `PlatformDarwin`, device support, MacOSX, remote Apple platforms, and simulator platforms on Darwin hosts.

## Risks
Simulator support is intentionally Apple-host-only; non-Darwin builds must not require CoreSimulator/ObjCXX symbols. Missing tablegen dependencies would break generated property includes. Link dependency changes are high risk because this plugin spans many Darwin platform variants.

## Test/build signals
Build signals include generated property artifacts, successful non-Darwin builds with simulator source optional, and successful Darwin builds with `objcxx` and simulator support. Runtime smoke tests should confirm Darwin settings and expected Apple platform plugins register.
