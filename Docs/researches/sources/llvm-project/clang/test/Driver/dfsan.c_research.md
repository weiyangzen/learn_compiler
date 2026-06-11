# Research: sources/llvm-project/clang/test/Driver/dfsan.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/dfsan.c`
Purpose: simple end-to-end check that `-fsanitize=dataflow` triggers DFSan IR instrumentation (`__dfsan`). Role: sanitizer pass enablement smoke test. Risk: pass pipeline changes could silently drop instrumentation.
