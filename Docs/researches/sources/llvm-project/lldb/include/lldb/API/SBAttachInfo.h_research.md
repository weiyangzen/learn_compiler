# Research: sources/llvm-project/lldb/include/lldb/API/SBAttachInfo.h

## Purpose
`SBAttachInfo` is the public parameter object for attaching LLDB to processes. It captures process identity, wait/async behavior, user/group filters, listeners, and scripted-process settings.

## Important APIs and Data Structures
Constructors support empty, PID, process-name with wait flag, and process-name with wait plus async flag. Methods set/get PID, executable, wait-for-launch, ignore-existing, resume count, process plugin, user/group/effective IDs, parent PID, listeners, shadow listener, scripted process class, and scripted process dictionary. Storage is `ProcessAttachInfoSP`.

## Control Flow
Client code configures an `SBAttachInfo`, then passes it to `SBTarget::Attach` or platform attach flows. The object conveys synchronous/asynchronous behavior and event listener routing to the process launch/attach implementation.

## Dependencies
The header includes `SBDefines.h` and references `SBTarget`, `SBFileSpec`, `SBListener`, and `SBStructuredData`. It friends `SBTarget`, `SBPlatform`, and `ScriptInterpreter`.

## Integration Points
This type integrates target attach APIs, platform attach APIs, process event broadcasting, and scripted process plugins. Listener fields influence event delivery after attach starts.

## Risks
The overloaded wait-for-launch APIs also imply sync/async behavior, which clients can misconfigure. Listener lifetime and validity matter. Scripted process dictionaries need validation by the receiving plugin.

## Test/Build Signals
Tests should cover PID attach, name attach with wait and async modes, listener selection, ID filters, and scripted-process fields. Header compile and Python/SWIG binding generation are important signals.
