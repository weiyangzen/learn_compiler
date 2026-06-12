# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedInterface.h

## Purpose
Declares the common base for all LLDB scripted interfaces.

## Important APIs and Data Structures
`ScriptedInterface` stores the script object instance and metadata, declares abstract-method requirements, provides optional scripted module path lookup, abstract-method extraction, and error/log helper routines.

## Control Flow
Concrete interfaces share object lifetime and metadata through this base. Calls into script backends use helpers to validate required methods and convert errors to LLDB `Status` values.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
The base class controls cross-language error reporting. Losing script exceptions or accepting missing abstract methods causes confusing plugin failures.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
