# Research: sources/llvm-project/libunwind/include/CMakeLists.txt

## Purpose
This CMake file declares the libunwind public header interface target and optional header install rules.

## Important APIs/Data Structures
It defines `files` containing `__libunwind_config.h`, `libunwind.h`, `libunwind.modulemap`, `mach-o/compact_unwind_encoding.h`, `unwind_arm_ehabi.h`, `unwind_itanium.h`, and `unwind.h`. It creates the `unwind-headers` interface library.

## Control Flow
CMake adds the include directory to `unwind-headers`. If `LIBUNWIND_INSTALL_HEADERS` is enabled, it installs each listed header into the configured include directory and creates install helper targets for single-configuration generators.

## Dependencies
The file depends on top-level variables `LIBUNWIND_INSTALL_HEADERS` and `LIBUNWIND_INSTALL_INCLUDE_DIR`.

## Integration Points
`src/CMakeLists.txt` links object libraries against `unwind-headers`. Install targets depend on `install-unwind-headers` when library installation is enabled.

## Risks
The `files` list is authoritative for installation; forgetting a public header here causes incomplete installs. Directory preservation for `mach-o/compact_unwind_encoding.h` relies on `get_filename_component(dir ...)`.

## Test/Build Signals
Building libunwind targets validates the interface include path. Running the install component validates that public headers land under the expected include layout.
