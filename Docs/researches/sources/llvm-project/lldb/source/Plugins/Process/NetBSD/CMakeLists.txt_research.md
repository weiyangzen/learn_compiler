# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/CMakeLists.txt

## Purpose
This CMake file defines the LLDB NetBSD native process plugin library.

## Important APIs/data structures
The main declaration is `add_lldb_library(lldbPluginProcessNetBSD ...)`, listing `NativeProcessNetBSD.cpp`, `NativeRegisterContextNetBSD.cpp`, `NativeRegisterContextNetBSD_x86.cpp`, and `NativeThreadNetBSD.cpp`.

## Control flow
CMake adds the library with LLVM `Support` as a link component and links it against LLDB host, symbol, target, utility, POSIX process, ProcessUtility, and the system `util` library.

## Dependencies
The target depends on NetBSD-specific system headers and libutil APIs used by the implementation, plus LLDB POSIX and utility process code.

## Integration points
The compiled library provides native-process support for LLDB's gdb-remote server/native debugging on NetBSD.

## Risks
The target is platform-specific; attempting to build it without NetBSD headers or `util` will fail. Source-list drift could omit architecture register support.

## Test/build signals
Build signals include successful compile/link on NetBSD and expected exclusion or guarded configuration on non-NetBSD environments.
