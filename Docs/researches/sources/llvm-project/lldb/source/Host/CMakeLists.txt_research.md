# Research: sources/llvm-project/lldb/source/Host/CMakeLists.txt

## Purpose

`Host/CMakeLists.txt` defines the `lldbHost` library source set, platform-specific host implementation selection, optional feature sources, system libraries, and allowed internal dependencies. It is the build integration point for LLDB's host abstraction layer.

## Important APIs and Data Structures

- The `add_host_subdirectory(group ...)` CMake macro appends files to `HOST_SOURCES` and assigns source groups.
- Common sources include diagnostics rendering, ConPTY sequence handling, filesystems, sockets, terminals, process launch info, monitoring, native process/thread abstractions, and compression helpers.
- Platform branches select Windows, POSIX, Darwin, Linux/Android, FreeBSD, NetBSD, OpenBSD, or AIX host sources.
- `add_lldb_library(lldbHost NO_PLUGIN_DEPENDENCIES ...)` creates the final library with headers, LLVM components, linked libraries, and allowed internal dependencies.

## Control Flow

The file first handles Apple local submodule visibility on older deployment targets and defines `_ALL_SOURCE` for AIX. It then accumulates common sources, optional editline support, and either Windows-specific sources or POSIX plus OS-specific sources. Android adds `android/HostInfoAndroid.cpp` after Linux sources. AIX adds `aix/Host.cpp`, `aix/HostInfoAIX.cpp`, and `aix/Support.cpp`. The bottom section builds extra library lists for NetBSD `kvm`, libxml2, libdl, libedit, LZMA, Windows `psapi`, and static libedit `gpm`, then declares `lldbHost`.

## Dependencies

The build depends on CMake variables such as `CMAKE_SYSTEM_NAME`, `LLDB_ENABLE_LIBEDIT`, `LLDB_ENABLE_LIBXML2`, `LLDB_ENABLE_LZMA`, `HAVE_LIBDL`, `WIN32`, `LLVM_BUILD_STATIC`, `APPLE_EMBEDDED`, and `LLVM_ENABLE_LOCAL_SUBMODULE_VISIBILITY`. The resulting library links LLVM `Object` and `Support`, `lldbUtility`, optional system libraries, and `lldbHostMacOSXObjCXX` when applicable.

## Integration Points

Every LLDB component that needs host filesystem, process, terminal, socket, threading, or platform information links against `lldbHost`. The file wires common helpers such as `common/ConPTYUtils.cpp` and `common/DiagnosticsRendering.cpp` together with platform-specific implementations like AIX and Android host-info files.

## Risks

Platform source selection is mutually exclusive in several branches, so missing or misplaced files can remove host functionality on a target OS. Optional libraries must match feature flags or static builds can fail at link time. The Apple module workaround affects compile flags for the whole directory on specific deployment targets. AIX requires `_ALL_SOURCE` for system interfaces used by the platform files.

## Test/Build Signals

Build signals include configuring and compiling LLDB on Windows, Darwin, Linux, Android, FreeBSD, NetBSD, OpenBSD, and AIX with combinations of libedit, libxml2, LZMA, libdl, and static linking. Runtime signals include host process discovery, filesystem operations, terminal/PTY behavior, diagnostics rendering, and platform host-info calls on each selected source set.
