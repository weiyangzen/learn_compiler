# Research: sources/llvm-project/lldb/include/lldb/Utility/Diagnostics.h

## Purpose
`Diagnostics` coordinates LLDB diagnostic bundle creation and reporting. It provides a singleton-style service that can create output directories, collect text diagnostics, run registered callbacks, and dump diagnostic logs.

## Important APIs/Data Structures
`lldb_private::Diagnostics` exposes `Create`, `Dump`, `Report`, `Instance`, `Enabled`, `Initialize`, `Terminate`, and `CreateUniqueDirectory`. Callback support is modeled with `using Callback = std::function<llvm::Error(const FileSpec &)>` and `CallbackID`; callback entries carry an id, function, and description. Internally it stores reported messages in an `llvm::StringSet`, callbacks in a `SmallVector`, and guards callback mutation with a mutex.

## Control Flow
Clients initialize the global diagnostics instance, register callback functions elsewhere in the implementation, and call `Report` when notable diagnostic text should be retained. `Create` chooses or prepares a diagnostics directory. `Dump` writes the diagnostics log and invokes callbacks against that directory, returning success/failure through booleans or `llvm::Error`.

## Dependencies
The header depends on `FileSpec` for diagnostic directories, `Log` for LLDB logging integration, and LLVM `SmallVector`, `StringSet`, and `Error`. It also uses standard function, mutex, optional, and vector facilities.

## Integration Points
This utility integrates with command-line diagnostics collection, crash or failure reporting, log dumping, and plugin-specific diagnostic callbacks. `FileSpec` is the shared path representation, while LLVM `Error` keeps callback failure propagation compatible with LLVM-style APIs.

## Risks
Callback ordering and failure handling matter because one bad callback can affect bundle completeness. The singleton lifecycle also risks use before `Initialize` or after `Terminate`. Concurrent registration/removal is guarded, but callbacks themselves must be safe and should not assume stable external state.

## Test/Build Signals
Tests should cover singleton enablement, directory creation, duplicate diagnostic messages, callback add/remove behavior, callback errors, and dumps to explicit and generated directories. Build signals include correct linkage of callback and logging implementation symbols.
