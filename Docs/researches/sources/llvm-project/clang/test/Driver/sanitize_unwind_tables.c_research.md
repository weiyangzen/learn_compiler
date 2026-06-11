# Research: sources/llvm-project/clang/test/Driver/sanitize_unwind_tables.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sanitize_unwind_tables.c`
Purpose: verifies sanitizer-enabled builds force unwind tables with `-funwind-tables=2` on supported targets/sanitizers. It covers ASan, MSan, TSan, DFSan, and HWASan on Linux/Android triples, so the main dependency is target-specific driver policy rather than source code. Risk: broad but shallow; it protects a critical runtime requirement for stack unwinding but only via emitted cc1 args.
