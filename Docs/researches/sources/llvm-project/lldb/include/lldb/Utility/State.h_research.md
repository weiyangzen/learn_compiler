# Research: sources/llvm-project/lldb/include/lldb/Utility/State.h

## Purpose
`State.h` declares helpers for converting LLDB process/thread state and permission enums into readable strings and classifying state as running or stopped.

## Important APIs/Data Structures
The API includes `StateAsCString(lldb::StateType)`, `StateIsRunningState`, `StateIsStoppedState`, and `GetPermissionsAsCString(uint32_t)`. It also specializes `llvm::format_provider<lldb::StateType>` so LLVM formatting emits the state string.

## Control Flow
Callers pass an LLDB state enum to stringification or classification helpers. Running/stopped helpers apply LLDB's state model, with `must_exist` controlling how nonexistent states are considered stopped. Permission masks are converted into textual permission descriptions.

## Dependencies
The header depends on LLDB enumerations, LLVM `StringRef`, format providers, raw ostream, and standard cstdint.

## Integration Points
Process control, thread state reporting, event logs, command output, and formatted diagnostics use these helpers for consistent state text and state grouping.

## Risks
Enum drift is the main risk: new `StateType` values must be reflected in stringification and classification. Misclassifying transitional states can affect wait loops or command behavior. Permission text must remain aligned with LLDB permission bit definitions.

## Test/Build Signals
Tests should cover every state enum, running/stopped classification, nonexistent-state behavior, permission mask formatting, and LLVM `formatv` integration.
