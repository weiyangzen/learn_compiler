# Research: sources/llvm-project/lldb/include/lldb/API/SBDefines.h

## Purpose
`SBDefines.h` centralizes public SB API export macros, base LLDB includes, forward declarations, and callback typedefs. It is the foundation header for most LLDB API declarations.

## Important APIs and Data Structures
It defines or preserves `LLDB_API`, conditionally neutralizes deprecation macros for SWIG or old C++ modes, forward-declares many `SB*` classes, and defines callback typedefs for breakpoint hits, debugger destruction, command printing, and platform module location.

## Control Flow
There is no runtime control flow. Preprocessor logic chooses import/export attributes on Windows and adjusts deprecation annotations for binding generation or language standard limitations.

## Dependencies
The header includes `lldb/lldb-defines.h`, `lldb/lldb-enumerations.h`, `lldb/lldb-forward.h`, `lldb/lldb-types.h`, `lldb/lldb-versioning.h`, and `<cstdio>`.

## Integration Points
Nearly every public SB header includes this file. It defines ABI visibility and shared callback signatures used by breakpoints, debuggers, commands, and platforms.

## Risks
Changes here have broad ABI and build impact. The conditional uses `_cplusplus`, which must match compiler macro expectations; mistakes could affect deprecation annotations. Forward declarations must stay synchronized with public API classes.

## Test/Build Signals
Build signals include compiling public headers on Windows and non-Windows, SWIG binding generation, and callback signature compatibility tests. A broad LLDB API compile test will catch most regressions.
