# Research: sources/llvm-project/flang/include/flang/Runtime/main.h

## Purpose
Declares startup hooks used by generated Fortran main program support to initialize runtime program state and byteswap I/O behavior.

## Important APIs/Data Structures
- Forward declaration `struct EnvironmentDefaultList`.
- `ProgramStart(int, const char *[], const char *[], const EnvironmentDefaultList *)`.
- `ByteswapOption()` for `-byteswapio`.
- Uses C/C++ compatibility and runtime entry-name macros.

## Control Flow
Program startup code calls `ProgramStart` with argc/argv, environment, and default environment settings. `ByteswapOption` records or activates byte-swapping behavior for I/O.

## Dependencies
Includes `c-or-cpp.h` and `entry-names.h`.

## Integration Points
Integrated with generated main program scaffolding and runtime I/O initialization. `EnvironmentDefaultList` likely describes compile/runtime defaults for environment-controlled behavior.

## Risks
Startup ABI must match the generated main wrapper exactly. Incorrect environment/default handling can affect all runtime services. Byteswap option state must be initialized before relevant I/O operations.

## Test/Build Signals
Build/link tests should confirm generated main code resolves these symbols. Runtime tests should cover command arguments/environment visibility and byte-swapped I/O option behavior.
