# Research: sources/llvm-project/lldb/bindings/CMakeLists.txt

## Purpose
Shared CMake setup for LLDB SWIG bindings. It discovers SWIG interface/source/header inputs, defines common SWIG flags, and delegates to Python and/or Lua binding subdirectories.

## Important APIs/Data Structures
- Variables: `SWIG_INTERFACES`, `SWIG_SOURCES`, `SWIG_HEADERS`, `SWIG_PRIVATE_HEADERS`, `SWIG_COMMON_FLAGS`, `framework_arg`, and `DARWIN_EXTRAS`.
- Functions: `create_relative_symlink` and `add_swig_wrapper`.

## Control Flow
The file globs interface and SWIG inputs, excludes private headers from public SWIG dependencies, configures common flags, defines helper functions, and conditionally adds `python` and `lua` binding directories.

## Dependencies
Depends on LLDB source/binary include directories, generated `SBLanguages.h`, SWIG executable/version found by config, and CMake host platform behavior for symlink versus copy.

## Integration Points
The Python and Lua binding CMake files consume the common variables and helper functions. LLDB library targets can call `add_python_wrapper` or `add_lua_wrapper` to compile generated wrapper sources.

## Risks
`file(GLOB...)` dependencies can miss new files until reconfigure. Symlink behavior differs on non-Unix hosts. Header dependency sets must exclude private headers to avoid overexposing private APIs.

## Test/Build Signals
Build signals include generated `LLDBWrapPython.cpp`, `LLDBWrapLua.cpp`, wrapper targets, and successful compilation of targets that include SWIG wrapper sources.
