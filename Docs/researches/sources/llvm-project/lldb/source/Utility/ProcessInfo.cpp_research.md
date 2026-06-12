# Research: sources/llvm-project/lldb/source/Utility/ProcessInfo.cpp

## Purpose
Implements LLDB utility objects for process launch/instance metadata and process matching. `ProcessInfo` stores executable, arguments, environment, architecture, PID, listeners, and optional scripted metadata. `ProcessInstanceInfo` formats discovered process records. `ProcessInstanceInfoMatch` checks whether a discovered process satisfies a requested filter.

## Important APIs/Data Structures
Key methods include `ProcessInfo::Clear`, `SetExecutableFile`, `SetArguments`, `Dump`, `GetName`, `GetArg0`, and `IsScriptedProcess`. `ProcessInstanceInfo::Dump`, `DumpTableHeader`, and `DumpAsTableRow` produce human-facing diagnostics. `ProcessInstanceInfoMatch` exposes `ArchitectureMatches`, `NameMatches`, `ProcessIDsMatch`, `UserIDsMatch`, `Matches`, `MatchAllProcesses`, and `Clear`.

## Control Flow
Launch metadata is populated by constructors and setter calls. Argument setters optionally treat argv[0] as the executable without resolving paths, preserving remote-platform semantics. Dump routines print fields conditionally based on validity flags and verbosity. Matching short-circuits through architecture, IDs, user/group IDs, and name matching.

## Dependencies
Uses `ArchSpec`, `Args`, `Environment`, `FileSpec`, `Stream`, `StreamString`, `ScriptedMetadata`, and `UserIDResolver`. Formatting uses LLVM string helpers and optional values.

## Integration Points
Platform process listing and launch code can use these classes as the common metadata contract. Table output integrates with command/UI presentation, and user/group name resolution is delegated through `UserIDResolver`.

## Risks
`MatchAllProcesses` returns false when `m_match_all_users` is true, which is easy to misread. `DumpAsTableRow` prints `m_arg0` plus all arguments for verbose/show-args, so callers must maintain arg0 consistently. Remote paths intentionally skip local resolution.

## Test/Build Signals
Build coverage requires Utility linkage. Behavioral tests should cover executable-as-first-arg, scripted metadata truthiness, verbose/non-verbose table rows, invalid IDs, and process filters for architecture, PID/parent PID, UID/GID, and name-match modes.
