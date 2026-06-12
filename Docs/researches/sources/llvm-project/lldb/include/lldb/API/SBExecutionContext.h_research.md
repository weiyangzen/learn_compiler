# Research: sources/llvm-project/lldb/include/lldb/API/SBExecutionContext.h

## Purpose
`SBExecutionContext` is the public SB API handle for an LLDB execution context. It packages the currently relevant target, process, thread, and frame so API clients and scripting bridges can pass a debugging location through one value.

## Important APIs/Data Structures
The class exposes constructors from `SBTarget`, `SBProcess`, `SBThread`, and `SBFrame`, plus copy/assignment and accessors `GetTarget`, `GetProcess`, `GetThread`, and `GetFrame`. Internally it owns a mutable `lldb::ExecutionContextRefSP` and exposes protected `get()` for trusted API layers.

## Control Flow
Typical flow starts with a more specific object, constructs an execution context from it, then consumers ask for the available target/process/thread/frame. The context is a reference-style wrapper; the header does not define execution behavior itself.

## Dependencies
It includes `SBDefines.h` and forward-declares script interpreter/SWIG bridge internals. It depends on LLDB shared pointer typedefs and `lldb_private::ExecutionContextRef`.

## Integration Points
Friends include `SBCommandInterpreter`, `SBInstructionList`, Python SWIG bridge, and `ScriptInterpreter`, indicating use by command execution, disassembly descriptions, and script callbacks.

## Risks
Validity depends on the underlying context reference remaining meaningful. The `SBThread` constructor cannot take `const &`, which is an API caveat for bindings and callers.

## Test/Build Signals
Build coverage should catch incomplete forward declarations or ABI changes. Tests should exercise context creation from target, process, thread, and frame and verify missing lower-level objects return invalid SB handles rather than crashing.
