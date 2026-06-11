# Research: sources/llvm-project/clang/test/CodeGen/availability-check-driverkit.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/availability-check-driverkit.c`
Purpose: ensures DriverKit availability checks lower to `__isPlatformVersionAtLeast` with the right platform ID and version tuple. The only function is `use_at_available`. Integration is platform-specific availability lowering; low complexity.
