# Research: sources/llvm-project/libc/src/__support/OSUtil/CMakeLists.txt

## Purpose
Selects and aliases the OS-specific utility target for the current libc target OS.

## Important APIs/Data Structures
The build creates an `osutil` object-library alias pointing to `libc.src.__support.OSUtil.${LIBC_TARGET_OS}.${LIBC_TARGET_OS}_util`.

## Control Flow
CMake returns if the OS subdirectory does not exist, adds the subdirectory, computes the expected target name, returns if that target was not created, and then creates the alias.

## Dependencies
Dependencies are supplied by the selected OS subdirectory.

## Integration Points
Code that depends on `libc.src.__support.OSUtil.osutil` receives the platform-specific exit, I/O, syscall, or fcntl support.

## Risks
The alias relies on strict target naming conventions in each OS subdirectory. Unsupported OS directories silently skip the alias.

## Test/Build Signals
Build checks should verify alias creation for Linux, Darwin, FreeBSD, GPU, and baremetal configurations, and graceful skipping for unsupported OS values.
