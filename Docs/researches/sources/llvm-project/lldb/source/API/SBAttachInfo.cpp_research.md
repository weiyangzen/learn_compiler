# Research: sources/llvm-project/lldb/source/API/SBAttachInfo.cpp

## Purpose
`SBAttachInfo.cpp` implements `SBAttachInfo`, the public configuration object used when attaching LLDB to an existing or future process. It collects process identity, executable path, filtering credentials, listeners, and scripted-process metadata.

## Important APIs/Data Structures
The class owns a cloned/shared `ProcessAttachInfo` via `m_opaque_sp`. APIs cover process id, resume count, process plugin, executable `SBFileSpec`, wait-for-launch/async/ignore-existing, real and effective uid/gid, parent pid, listener and shadow listener, scripted process class name, and scripted process dictionary.

## Control Flow
Constructors initialize `ProcessAttachInfo` either empty, by pid, or by executable path plus wait/async flags. Setters write directly into `ProcessAttachInfo`; getters return primitive values, wrapped file specs/listeners, or structured data. Structured scripted metadata is converted through `ScriptedMetadata`.

## Dependencies
This file depends on `ProcessAttachInfo`, `SBFileSpec`, `SBListener`, `SBStructuredData`, `Utils::clone`, and scripted metadata utilities.

## Integration Points
`SBAttachInfo` is consumed by target/process attach APIs. Listener fields connect attach events to SB event delivery, and scripted-process fields integrate the API layer with Python/scripted process plugins.

## Risks
Attach behavior is platform and process-plugin dependent. Invalid ids use sentinel conventions, and listener ownership must remain clear. Scripted-process dictionaries can fail later if the structured data shape does not match plugin expectations.

## Test/Build Signals
Coverage should exercise pid attach, wait-for executable attach, async flags, uid/gid validity flags, listener round trips, and scripted-process class/dictionary preservation. Build signals include header/API compatibility with `ProcessAttachInfo`.
