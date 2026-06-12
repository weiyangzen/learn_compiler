# Research: sources/llvm-project/lldb/include/lldb/Target/RegisterCheckpoint.h

## Purpose
`RegisterCheckpoint.h` defines a small object used to save and restore register state. It supports both raw register-byte backups and protocol-level checkpoint cookies represented through the inherited `UserID`.

## Important APIs/Data Structures
`RegisterCheckpoint` inherits `UserID`. The `Reason` enum distinguishes `eExpression`, where a remote protocol may save registers via a push/pop cookie, from `eDataBackup`, where raw bytes must be captured in `m_data_sp`.

The main public API is construction with a reason plus mutable and const `GetData` accessors returning `WritableDataBufferSP`.

## Control Flow
Register contexts receive a checkpoint object through `ReadAllRegisterValues(RegisterCheckpoint&)` and `WriteAllRegisterValues(const RegisterCheckpoint&)`. Implementations either fill `m_data_sp` with full register data or store a remote checkpoint identifier in the `UserID` base depending on reason and backend support.

## Dependencies
The header includes `StackID`, `UserID`, and LLDB private declarations for data buffer shared pointer types. `StackID` is included but not directly referenced in this header's declarations.

## Integration Points
Expression evaluation and other operations that temporarily alter thread registers use `RegisterCheckpoint` to restore state. It integrates directly with `RegisterContext` push/pop APIs and remote stubs that can checkpoint state server-side.

## Risks
Reason semantics matter: `eDataBackup` callers expect actual bytes, while `eExpression` may permit remote cookies. A backend that silently stores no data and no valid cookie can make register restoration fail after expression execution.

## Test/Build Signals
Tests should exercise checkpoint creation for both reasons, raw register save/restore through `RegisterContext`, remote-cookie save/restore if supported, and failure paths when raw backup is required but unavailable.
