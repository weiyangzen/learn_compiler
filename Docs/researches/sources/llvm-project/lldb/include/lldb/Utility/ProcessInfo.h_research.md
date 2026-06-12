# Research: sources/llvm-project/lldb/include/lldb/Utility/ProcessInfo.h

## Purpose
`ProcessInfo.h` defines LLDB's portable process metadata containers and matching criteria. It represents launch/query details, live process instance information, process lists, and filters used to find processes.

## Important APIs/Data Structures
`ProcessInfo` stores executable `FileSpec`, argument zero, `Args`, `Environment`, architecture, pid, uid/gid, scripted metadata, and listener pointers. `ProcessInstanceInfo` extends it with effective uid/gid, parent pid, process group/session IDs, CPU time fields, priority, zombie, and core-dumping flags. `ProcessInfoList` wraps a vector of `ProcessInstanceInfo`. `ProcessInstanceInfoMatch` stores match criteria and exposes architecture, name, pid, user, all-process, and overall `Matches` checks.

## Control Flow
Launch and query code fills a `ProcessInfo` or `ProcessInstanceInfo` from platform data. Dump methods render detailed or table output. Match objects are configured with process-name matching, user matching, pid constraints, and architecture constraints, then applied to candidate process info records.

## Dependencies
The header depends on `ArchSpec`, `Args`, `Environment`, `FileSpec`, `NameMatches`, `StructuredData`, and standard optional/vector. It forward-declares `UserIDResolver`.

## Integration Points
This type connects platform process enumeration, attach-by-name/pid logic, launch configuration, scripted processes, listeners, and UI/table output. `NameMatches` and `FileSpec` provide shared matching semantics for process executable names.

## Risks
Validity sentinel values like `UINT32_MAX` and `LLDB_INVALID_PROCESS_ID` must be respected. Different platforms may not provide every timing or identity field. Matching all users versus current user can change attach scope and security behavior. Scripted metadata and listener pointers add ownership/lifetime concerns.

## Test/Build Signals
Tests should cover clearing/default invalid state, argument/executable synchronization, environment storage, dump formatting, platform-specific optional fields, and `ProcessInstanceInfoMatch` combinations. Build failures affect platform, process, and attach code.
