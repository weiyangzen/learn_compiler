# Research: sources/llvm-project/lldb/source/Host/netbsd/HostNetBSD.cpp

## Purpose
Implements NetBSD process enumeration and process information lookup for LLDB.

## Important APIs/Data Structures
- `Host::FindProcessesImpl` and `Host::GetProcessInfo` are the public host hooks.
- Helpers collect process arguments, executable path, CPU architecture, parent/user/group IDs, and process filtering data.
- Uses NetBSD `kvm`/`sysctl`/proc structures plus ELF parsing.

## Control Flow
Enumeration walks kernel process entries, skips LLDB itself, kernel/zombie/traced/exiting processes, applies user filtering, fills `ProcessInstanceInfo`, obtains args/executable/architecture, and runs `ProcessInstanceInfoMatch`. Single-process lookup seeds the pid and applies the same metadata helpers.

## Dependencies
Depends on NetBSD headers (`kvm.h`, `sysctl`, `proc`, `exec`, `ptrace`), LLDB `Host`, `HostInfo`, `FileSystem`, `ProcessInfo`, `DataExtractor`, logging, and LLVM ELF/host target parsing.

## Integration Points
Backs NetBSD attach-by-name, process listing, and process metadata APIs in the shared LLDB host layer.

## Risks
Kernel process interfaces are permission- and version-sensitive. Process exit races can invalidate entries mid-query. Shell argument expansion is unimplemented in this backend.

## Test/Build Signals
NetBSD runtime tests should cover process list matching, user filters, `GetProcessInfo`, architecture detection, argument extraction, and unimplemented shell expansion status.
