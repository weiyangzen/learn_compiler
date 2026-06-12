# Research: sources/llvm-project/libcxx/utils/generate_libcxx_cppm_in.py

## Purpose
This generator writes libc++ C++20 module interface input files, `std.cppm.in` and `std.compat.cppm.in`, from centralized header metadata.

## Important APIs and Data Structures
`write_file(module)` emits one module input file. It uses `module_headers`, `module_c_headers`, `header_restrictions`, `headers_not_available`, and `libcxx_root` from `libcxx.header_information`. The accepted module names are exactly `std` and `std.compat`.

## Control Flow
The command-line entry validates one argument and then calls `write_file()`. The writer emits a global module fragment, includes `<__config>`, includes all eligible headers for `std` or only C-wrapper module headers for `std.compat`, conditionally guarding restricted headers. It then emits a Windows-excluded `__has_include` validation block for headers listed as not yet available, declares the exported module, imports `std` from `std.compat`, and leaves CMake substitution markers for module include sources.

## Dependencies
The script depends on Python `os.path`, `sys`, and `libcxx.header_information`. The generated files depend on libc++ module source generation and CMake variables `@LIBCXX_MODULE_STD_INCLUDE_SOURCES@` and `@LIBCXX_MODULE_STD_COMPAT_INCLUDE_SOURCES@`.

## Integration Points
Generated `.cppm.in` files live under `libcxx/modules` and are used by the libc++ build to produce standard library module interface units. They integrate with header restrictions and unavailable-header tracking maintained in `header_information.py`.

## Risks
Missing or stale `header_information` entries can omit headers from modules or include headers that cannot be built under a feature-disabled configuration. The unavailable-header `__has_include` check is disabled on Windows to avoid detecting SDK/STL headers, leaving less validation there. The script overwrites module templates directly.

## Test/Build Signals
Useful signals include successful generation for both `std` and `std.compat`, successful CMake configuration that substitutes module include source markers, and module build/tests that import `std` and `std.compat`.
