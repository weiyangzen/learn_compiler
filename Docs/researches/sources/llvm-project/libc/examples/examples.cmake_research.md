# Research: sources/llvm-project/libc/examples/examples.cmake

## Purpose
Defines the helper CMake function used to build LLVM libc example executables.

## Important APIs/data structures
`add_example(name ...)` wraps `add_executable` and applies link options based on either `LLVM_LIBC_FULL_BUILD` or `LIBC_OVERLAY_ARCHIVE_DIR`.

## Control flow
The function creates an executable from `ARGN`. In full-build mode it links statically with compiler-rt and lld; in overlay mode it adds the overlay archive directory and links `libllvmlibc.a`; otherwise it stops configuration with `message(FATAL_ERROR)`.

## Dependencies
Depends on CMake, compiler-rt/lld for full builds, and an existing overlay archive directory for overlay builds.

## Integration points
Included by individual examples such as `hello_world/CMakeLists.txt`.

## Risks
Examples cannot configure unless one of the two expected libc build modes is selected. Static link options may be platform-sensitive.

## Test/build signals
Configuring an example in full-build or overlay mode and successfully linking the executable validates this helper.
