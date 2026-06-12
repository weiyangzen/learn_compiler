# Research: sources/linux/include/linux/ptrace_api.h

## Purpose
Acts as a compatibility include that simply includes `linux/ptrace.h`.

## Important APIs/Data Structures
No new APIs or data structures are defined; all exposed content comes from `linux/ptrace.h`.

## Control Flow
Including this header delegates preprocessing directly to `linux/ptrace.h`.

## Dependencies
Depends entirely on `linux/ptrace.h`.

## Integration Points
Legacy or compatibility users can include this name while receiving the main ptrace API.

## Risks
Any perceived separate API surface is misleading. Changes to `linux/ptrace.h` fully define this header's behavior.

## Test/Build Signals
Compile-only coverage of users that include `ptrace_api.h` is sufficient.
