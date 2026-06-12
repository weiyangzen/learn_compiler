# Research: sources/llvm-project/lldb/source/Host/openbsd/Host.cpp

## Purpose
Implements OpenBSD-specific process enumeration and process metadata lookup for LLDB.

## Important APIs/Data Structures
- `Host::FindProcessesImpl` enumerates processes into `ProcessInstanceInfoList`.
- `Host::GetProcessInfo` fills a single `ProcessInstanceInfo`.
- Helpers obtain args, CPU type, executable path, user/group IDs, and parent pid from OpenBSD kernel interfaces.
- `Host::ShellExpandArguments` is unimplemented.

## Control Flow
The implementation queries process data through OpenBSD `sysctl`/kernel structures, filters out LLDB itself, kernel pid, zombies, traced/exiting processes, and disallowed users, then enriches remaining candidates with identity, executable, arguments, and architecture before applying `ProcessInstanceInfoMatch`.

## Dependencies
Depends on OpenBSD system headers (`sysctl`, `proc`, `ptrace`, `user`, `exec`), LLDB `Host`, `HostInfo`, `ProcessInfo`, `DataExtractor`, `StreamString`, and LLVM host target parsing.

## Integration Points
Provides the OpenBSD backend for LLDB process listing, attach matching, and process info retrieval.

## Risks
OpenBSD kernel structs and sysctl interfaces can change across releases. Permission restrictions and process-exit races can lead to partial data. Shell argument expansion is unavailable.

## Test/Build Signals
OpenBSD builds should compile this file only for that platform. Runtime tests should verify process filtering, attach candidate matching, `GetProcessInfo`, and unimplemented shell expansion behavior.
