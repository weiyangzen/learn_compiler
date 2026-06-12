# Research: sources/llvm-project/lldb/include/lldb/Target/Runtime.h

## Purpose
`Runtime.h` defines a minimal base class for process-associated runtime helpers. A runtime owns no process but keeps a raw `Process *`, exposes target access, and receives module-load notifications.

## Important APIs/Data Structures
`Runtime` stores `Process *m_process`. Public APIs are constructor, virtual destructor, disabled copy/assignment, `GetProcess`, `GetTargetRef`, and pure virtual `ModulesDidLoad(const ModuleList &)`.

## Control Flow
A concrete runtime is constructed with a process pointer. When process modules load, the process or target runtime manager calls `ModulesDidLoad`, allowing language/system/instrumentation runtime implementations to inspect new modules.

## Dependencies
The header includes `Process.h`, thereby depending on the process abstraction, target access, and `ModuleList`.

## Integration Points
Concrete runtime classes use `GetProcess` and `GetTargetRef` to interact with the debug session. The class is a simple base for runtime categories that need notification of module load events.

## Risks
The raw process pointer assumes the runtime lifetime is nested within the process lifetime. Including `Process.h` in this small header creates a heavy dependency. Implementations must avoid using the process during finalization.

## Test/Build Signals
Compile checks should include concrete runtime subclasses. Behavioral tests should confirm module-load notifications are delivered and that runtime teardown does not outlive or dereference a destroyed process.
