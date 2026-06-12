# Research: sources/llvm-project/lldb/source/Plugins/Process/CMakeLists.txt

## Purpose
Selects platform-specific LLDB process plugin subdirectories and always includes shared/core process plugins.

## Important APIs/data structures
`set_property` for plugin kind and dependency policy, conditional `add_subdirectory` calls for Linux, FreeBSD, NetBSD, AIX, OpenBSD, Windows, and unconditional additions for kernel/core/minidump/wasm/gdb-remote/utility plugins.

## Control flow
CMake sets process-plugin metadata, conditionally includes the native process plugin for the host OS plus POSIX helpers where applicable, then includes cross-platform postmortem, scripted, gdb-remote, utility, and core-file plugins.

## Dependencies
Depends on `CMAKE_SYSTEM_NAME`, LLDB's plugin CMake conventions, and tolerated dependency metadata for process/dynamic-loader cycles.

## Integration points
This is the parent build entry point for LLDB process plugins and controls which native backend is compiled for a given host.

## Risks
Incorrect OS matching can omit the native backend or include incompatible code. Unconditional plugin directories must remain portable across hosts.

## Test/build signals
CMake configuration should show the expected native process subdirectory for the host plus common plugin directories.
