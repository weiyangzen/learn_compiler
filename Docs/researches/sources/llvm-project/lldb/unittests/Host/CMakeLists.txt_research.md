# Research: sources/llvm-project/lldb/unittests/Host/CMakeLists.txt

## Purpose
This CMake file defines LLDB's `HostTests` target and selects host-layer unit tests based on platform capabilities.

## Important APIs/Data Structures
The `FILES` list contains common host tests, including connection, file action, filesystem, file, host info, host process, main loop, JSON transport, process launch, sockets, XML, and thread launcher tests. UNIX builds append POSIX-specific host and support tests. `LLDB_ENABLE_TERMIOS` appends terminal tests.

## Control Flow
CMake builds the source list, adds POSIX/terminal files conditionally, declares `HostTests` with LLDB host/core/utility/helper libraries and LLVM `TargetParser`, then adds the `common` subdirectory.

## Dependencies
The target links `lldbHost`, `lldbCore`, `lldbUtilityHelpers`, `lldbHostHelpers`, and `LLVMTestingSupport`, with LLVM `TargetParser` as a component dependency.

## Integration Points
This target aggregates tests for LLDB's OS abstraction layer: files, sockets, processes, terminal handling, JSON transports, and host information. Conditional source selection maps host tests to platform feature availability.

## Risks
The host test suite is platform-sensitive and can depend on networking, process-launch, terminal, and filesystem behavior. The common source list includes tests that may internally skip or guard platform-specific behavior.

## Test/Build Signals
Successful build shows host-layer test dependencies are available. Runtime pass/fail provides signal on core host abstractions used throughout LLDB's debugger, platform, process, and transport layers.
