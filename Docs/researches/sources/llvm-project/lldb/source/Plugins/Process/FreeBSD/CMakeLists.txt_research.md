# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/CMakeLists.txt

## Purpose
Builds LLDB's native FreeBSD process plugin.

## Important APIs/data structures
`add_lldb_library(lldbPluginProcessFreeBSD)`, FreeBSD native process/thread/register sources, `LINK_COMPONENTS Support`, and LLDB process utility/POSIX link libraries.

## Control flow
CMake compiles FreeBSD native process, architecture register contexts, x86 context, and thread support into one plugin library.

## Dependencies
Depends on LLDB host/symbol/target/utility libraries, POSIX process support, process utility code, and FreeBSD system headers used by individual sources.

## Integration points
Included by the parent process CMake file on FreeBSD hosts to provide lldb-server native debugging.

## Risks
The source list includes architecture-specific files gated by preprocessor macros; removing x86 or thread sources breaks factory coverage.

## Test/build signals
Successful build of `lldbPluginProcessFreeBSD` and link resolution against POSIX utilities are the build signals.
