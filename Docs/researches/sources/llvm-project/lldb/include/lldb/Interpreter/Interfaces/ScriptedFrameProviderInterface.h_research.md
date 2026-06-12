# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedFrameProviderInterface.h

## Purpose
Declares the scripting bridge that describes and supplies scripted stack frames.

## Important APIs and Data Structures
`ScriptedFrameProviderInterface` provides class description, priority, frame lookup by index, and frame count style operations.

## Control Flow
LLDB asks the provider for metadata and individual frame dictionaries; the provider then creates per-frame scripted interfaces for detailed queries.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Provider priority and indexing influence stack presentation. Off-by-one counts or expensive script calls can degrade every stop.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
