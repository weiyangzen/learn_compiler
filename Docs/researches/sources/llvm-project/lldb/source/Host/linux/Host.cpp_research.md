# Research: sources/llvm-project/lldb/source/Host/linux/Host.cpp

## Purpose
Implements Linux-specific process enumeration, process metadata collection, thread discovery, and TID-to-PID lookup using `/proc`.

## Important APIs/Data Structures
- `ProcessState` models Linux `/proc/[pid]/stat` states.
- `StatFields` stores the subset of stat fields LLDB consumes.
- Helpers read `/proc/[pid]/stat`, `status`, `cmdline`, `exe`, and `environ`.
- Public APIs are `Host::FindProcessesImpl`, `Host::FindProcessThreads`, `Host::GetProcessInfo`, `Host::ShellExpandArguments`, and `getPIDForTID`.

## Control Flow
`GetProcessAndStatInfo` clears and seeds `ProcessInstanceInfo`, reads executable/architecture from `/proc/[pid]/exe`, arguments from NUL-separated `cmdline`, environment from `environ`, then parses status/stat for IDs, timing, priority, tracer pid, thread-group id, zombie/core-dumping state. Enumeration scans numeric `/proc` directories, skips LLDB itself, traced and zombie processes, enforces user filtering, and applies `ProcessInstanceInfoMatch`. Thread discovery scans `/proc/[pid]/task` and inserts unseen tids.

## Dependencies
Uses Linux procfs, POSIX directory/readlink APIs, LLVM ELF class detection, LLDB `FileSystem`, `HostInfo`, `ProcessInfo`, and `linux/Support::getProcFile`.

## Integration Points
Backs Linux attach-by-name, process list, thread attach map population, and process metadata APIs. `getPIDForTID` supports lower-level thread handling by reading `Tgid`.

## Risks
Procfs is race-prone: processes can exit between directory scan and file reads. `dirent::d_type` can be `DT_UNKNOWN` on some filesystems, which this code does not treat as a directory. Shell expansion is unimplemented. ELF class detection reads only the header and maps to host 32/64 architectures, not arbitrary target triples.

## Test/Build Signals
Linux tests should cover process filtering, zombie/traced exclusion, cmdline/env parsing, deleted executable symlink suffix stripping, `/task` enumeration, `getPIDForTID`, and unimplemented shell expansion.
