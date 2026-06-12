# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_debugging.cpp

## Purpose
Implements TSan debugger/report inspection APIs exported through the sanitizer interface.

## Important APIs/Data Structures
Important APIs include report description/type/count getters, stack/memory-operation/location/mutex/thread accessors, `__tsan_locate_address`, and `__tsan_get_alloc_stack`.

## Control Flow
The functions cast opaque report pointers to `ReportDesc`, validate indexes, copy stack traces into caller buffers, expose report fields, and locate arbitrary addresses as shadow, meta shadow, heap, stack, TLS, or global via allocator/thread registry/symbolizer queries.

## Dependencies
Depends on TSan report/runtime/interface headers and sanitizer stack depot/symbolizer/allocator facilities.

## Integration Points
Debugger integrations and external tooling use these exported functions to inspect the current TSan report without parsing text output.

## Risks
Several paths assume the debugger has stopped other threads and intentionally avoid normal locking or use limited locking. Address location for globals depends on symbolizer success.

## Test/Build Signals
Build signal is exported sanitizer interface symbols. Runtime signal is debugger/tool queries returning consistent report metadata and allocation stack traces.
