# Research: sources/llvm-project/libcxxabi/cmake/Modules/HandleLibcxxabiFlags.cmake

## Purpose
Provides CMake macros for adding compile flags, link flags, and libraries to libc++abi configuration variables.

## Important APIs/Data Structures
Macros include `add_flags`, `add_flags_if`, `add_flags_if_supported`, `add_compile_flags`, `add_compile_flags_if_supported`, `add_c_compile_flags_if_supported`, `add_link_flags`, `add_link_flags_if_supported`, and library equivalents. They mutate `LIBCXXABI_COMPILE_FLAGS`, `LIBCXXABI_LINK_FLAGS`, and `LIBCXXABI_LIBRARIES`.

## Control Flow
Supported-flag macros mangle a flag into a variable name, call compiler-flag checks, then append conditionally. Non-probing macros append values directly.

## Dependencies
Includes `CheckCXXCompilerFlag` and shared `HandleFlags`; the C-flag helper relies on `check_c_compiler_flag` being available from the including context.

## Integration Points
Used by top-level and source CMake files to keep libc++abi compile/link setup consistent.

## Risks
Macros operate in caller scope, so ordering and variable state matter. Repeated calls can append duplicate flags. CMake list splitting later affects flags containing semicolons.

## Test/Build Signals
Flag support cache variables such as `CXX_SUPPORTS_*_FLAG` reveal probing results. Build command lines show the final accumulated flags.
