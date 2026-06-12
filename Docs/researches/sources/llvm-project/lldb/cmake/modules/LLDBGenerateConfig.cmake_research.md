# Research: sources/llvm-project/lldb/cmake/modules/LLDBGenerateConfig.cmake

## Purpose
Runs configure-time system feature checks and generates LLDB's host configuration header.

## Important APIs/Data Structures
- Checks symbols/includes/libraries such as `ppoll`, `ptsname_r`, `accept4`, `termios.h`, `sys/event.h`, `process_vm_readv`, `__NR_process_vm_readv`, and compression library support.
- Sets `LLDB_INSTALL_LIBDIR_BASENAME`, `LLDB_ENABLE_TERMIOS`, `LLDB_ENABLE_POSIX`, and config header input/output paths.

## Control Flow
The module runs CMake checks, maps results into LLDB variables, chooses default config header input/output paths if not already set, and calls `configure_file` to emit the generated header.

## Dependencies
Depends on CMake `CheckSymbolExists`, `CheckIncludeFile`, `CheckIncludeFiles`, and `CheckLibraryExists`, plus platform headers/libraries.

## Integration Points
Included at the end of `LLDBConfig.cmake`. The generated `lldb/Host/Config.h` is included by LLDB host/platform code.

## Risks
Configure probes can be affected by current compiler flags and sysroot. Duplicating LLVM checks under LLDB names requires consistency. Missing generated header breaks many source files.

## Test/Build Signals
Signals include successful configure checks and existence of `${CMAKE_CURRENT_BINARY_DIR}/include/lldb/Host/Config.h`, followed by compilation of host-dependent code.
