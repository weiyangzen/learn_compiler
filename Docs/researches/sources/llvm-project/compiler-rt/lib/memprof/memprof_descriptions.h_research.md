# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_descriptions.h

## Purpose
Declares MemProf description helpers for thread diagnostics. It is a narrow interface for converting runtime thread metadata to readable report components.

## Important APIs/Data Structures
Important declarations include `DescribeThread(MemprofThreadContext *context)` and `class MemprofThreadIdAndName`, whose `Get` method fills thread id and name fields.

## Control Flow
The control-flow contract is caller-driven: report code passes a thread context or user thread id, and the helper queries the MemProf thread registry data without owning thread lifecycle.

## Dependencies
Depends on MemProf thread context declarations and sanitizer common types. It keeps formatting declarations separate from implementation to avoid pulling report logic into every user.

## Integration Points
Integrates with diagnostics, interceptors that assign thread names, and any reports that need stable thread identity text.

## Risks
Risks include declaration drift with `MemprofThreadContext` and ambiguous behavior for missing or dead threads. Callers must handle absent names.

## Test/Build Signals
Build signals are inclusion by description/report sources. Tests should verify lookup behavior for current, named, unnamed, and exited threads.

## Additional Notes
Additional notes: The inline overload for `MemprofThread *` keeps callers from needing to null-check before describing a thread, while the fixed 128-byte name buffer avoids dynamic allocation in reporting paths. The formatted name convention is shared by report output and recursive parent-thread descriptions.
