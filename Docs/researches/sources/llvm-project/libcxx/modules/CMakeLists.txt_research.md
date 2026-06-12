# Research: sources/llvm-project/libcxx/modules/CMakeLists.txt

## Purpose
This CMake file defines the generated C++20 module source set for libc++ `std` and `std.compat` modules, copies module fragments, configures generated module interface files, and installs module artifacts.

## Important APIs/Data Structures
- `LIBCXX_MODULE_STD_SOURCES` lists 110 `std/*.inc` fragments for the primary standard module.
- `LIBCXX_MODULE_STD_COMPAT_SOURCES` lists 21 `std.compat/*.inc` fragments for global C compatibility exports.
- `generate-cxx-modules` is the aggregate target that depends on generated `CMakeLists.txt`, `std.cppm`, `std.compat.cppm`, copied fragments, and the modules manifest.
- CMake commands/functions observed: `set(LIBCXX_MODULE_STD_SOURCES)`, `set(LIBCXX_MODULE_STD_COMPAT_SOURCES)`, `set(LIBCXX_CONFIGURED_INCLUDE_DIRS)`, `set(LIBCXX_MODULE_STD_INCLUDE_SOURCES)`, `foreach(file)`, `set(LIBCXX_MODULE_STD_COMPAT_INCLUDE_SOURCES)`, `set(_all_modules)`, `set(src)`.

## Control Flow
- Builds include-source strings by iterating over the std and std.compat source lists.
- Configures generated module files from `CMakeLists.txt.in`, `std.cppm.in`, `std.compat.cppm.in`, and `modules.json.in`.
- Adds copy commands for every listed fragment into the generated module directory, then wires installation rules when `LIBCXX_INSTALL_MODULES` is enabled.

## Dependencies
- Depends on generated include directory variables, install directories, CMake path computation, and the source fragment lists in this file.
- Depends on template files in the modules directory and on the install component represented by the `cxx-modules` interface library.

## Integration Points
- Integrates all module fragment `.inc` files into concrete module interface units consumed by compilers with module support.
- Connects libc++ build-tree module generation with install-tree layout and the `libc++.modules.json` manifest.

## Risks
- The source lists are authoritative; missing or misordered entries cause exported module contents to diverge from headers.
- Generated include-directory ordering is significant because target-specific generated headers must interpose before generic generated headers.
- Installation and manifest relative paths must remain relocatable across install prefixes.

## Test/Build Signals
- Build signal: `generate-cxx-modules` should copy all listed fragments and configure the generated module interface units.
- Test signal: module build/import tests should compile imports of `std` and `std.compat` and verify exported names match their headers.
