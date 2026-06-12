# Research: sources/llvm-project/libsycl/tools/sycl-ls/CMakeLists.txt

## Purpose
This CMake file builds and installs the `sycl-ls` utility.

## Important APIs/Data Structures
It declares `add_executable(sycl-ls sycl-ls.cpp)`, adds LLVM and libsycl include paths, links `LLVMSupport`, `LLVMObject`, and the libsycl shared output, adds a dependency on the libsycl library target, conditionally disables RTTI, sets a Windows dependent-load flag, and installs the runtime.

## Control Flow
CMake creates the executable, wires it to libsycl build artifacts, probes compiler support for `-fno-rtti`, applies target options, and emits an install rule.

## Dependencies
The target depends on LLVM include/library variables, `${LIBSYCL_LIB_NAME}`, `${LIBSYCL_BUILD_INCLUDE_DIR}`, and `${LIBSYCL_SHARED_OUTPUT_NAME}`.

## Integration Points
`lit.cfg.py` resolves and runs `sycl-ls` to discover available devices. Users can also invoke the installed utility to inspect platforms/devices.

## Risks
The tool links directly to the shared libsycl output, so library path setup must be correct in build and install contexts. RTTI flag handling must match LLVM build options.

## Test/Build Signals
Successful tool build and lit's ability to run `sycl-ls` are the main signals. Windows load flag behavior needs platform-specific build validation.
