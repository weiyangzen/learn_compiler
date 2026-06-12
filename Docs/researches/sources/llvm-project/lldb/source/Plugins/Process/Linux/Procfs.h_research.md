# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/Procfs.h

## Purpose
`Procfs.h` declares Linux procfs query helpers used by LLDB's Linux process plugin code. It provides a small API surface for CPU topology and ptrace policy reads while hiding procfs file access and caching details from callers.

## Important APIs/data structures
The header exposes `GetProcfsCpuInfo()`, `GetAvailableLogicalCoreIDs(StringRef)`, `GetAvailableLogicalCoreIDs()`, and `GetPtraceScope()`. Return types use `llvm::Expected` to propagate I/O and parsing failures. CPU IDs are represented as `lldb::cpu_id_t`, with vector results returned either as owned vectors for parsing or `ArrayRef` for cached system-wide results.

## Control flow
The declarations imply two use modes: callers may pass captured `/proc/cpuinfo` contents for deterministic parsing, or call the no-argument helper to read and cache the system values. `GetPtraceScope()` is a direct value query for Yama's ptrace restriction setting.

## Dependencies
The file depends on `lldb/lldb-types.h` for CPU ID definitions, LLVM `Error`/`Expected`, and `<vector>`. It is scoped under `lldb_private::process_linux`, matching the Linux process plugin namespace.

## Integration points
Tracing and perf-related Linux code can use the logical core list to validate CPU selections. Attach and ptrace code can use `GetPtraceScope()` when reporting why an attach may be blocked. Tests can target `GetAvailableLogicalCoreIDs(StringRef)` without relying on live procfs.

## Risks
The public contract does not specify whether cached results can become stale after CPU hotplug or container namespace changes. `ArrayRef` return values depend on static storage in the implementation, so callers must not assume ownership.

## Test/build signals
Build success requires LLVM `Expected` and LLDB type headers. Test signals should include parsing mocked cpuinfo text and verifying that callers handle `Expected` failures rather than assuming procfs availability.
