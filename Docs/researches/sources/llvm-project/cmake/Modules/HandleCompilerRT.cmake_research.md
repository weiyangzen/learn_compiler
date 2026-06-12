# Research: sources/llvm-project/cmake/Modules/HandleCompilerRT.cmake

## Purpose
This module locates compiler-rt runtime libraries for a requested runtime name and target. It queries Clang for the builtins library and derives sibling runtime library paths from that location.

## Important APIs/data structures
- Functions: `cache_compiler_rt_library`, `get_component_name`, and `find_compiler_rt_library`.
- Cache variables: `COMPILER_RT_LIBRARY_<name>_<target>`.
- Inputs include `CMAKE_CXX_COMPILER`, `CMAKE_CXX_COMPILER_ID`, `CMAKE_CXX_COMPILER_TARGET`, `CMAKE_CXX_FLAGS`, `CMAKE_OSX_SYSROOT`, `MSVC`, and optional `TARGET`, `FLAGS`, `SHARED` arguments.

## Control flow
- `find_compiler_rt_library` returns `NOTFOUND` immediately unless the C++ compiler is Clang.
- It chooses a target from the argument or compiler target, runs Clang with `--rtlib=compiler-rt -print-libgcc-file-name`, strips the output, and caches the builtins path.
- On Apple it separately queries `--print-resource-dir` and uses `lib/darwin`.
- It derives requested runtime names by replacing the component in the builtins basename, optionally replacing static suffixes with `.so` for `SHARED`, then checks existence and caches the result.
- `get_component_name` adds Apple platform suffixes such as `osx`, `ios`, `iossim`, `tvos`, `watchos`, or warns for unknown SDKs.

## Dependencies
- Depends on Clang command-line behavior for runtime lookup.
- Depends on compiler-rt library naming conventions and Apple SDK path spelling.
- Uses CMake cache and `execute_process`.

## Integration points
- Used by runtimes that need to link against compiler-rt builtins or sibling compiler-rt libraries.
- Bridges compiler driver resource discovery into CMake build graph decisions.

## Risks
- Non-Clang compilers cannot use this path.
- Library name derivation assumes sibling files follow builtins naming conventions.
- Apple SDK pattern matching can miss new platforms and produce warnings or wrong suffixes.
- Cache keys include target names; empty or unusual targets can collide or be hard to inspect.

## Test/build signals
- Configure signal: status or warning messages report found/missing compiler-rt libraries.
- Build signal: targets linking requested runtime libraries resolve the cached paths successfully.
