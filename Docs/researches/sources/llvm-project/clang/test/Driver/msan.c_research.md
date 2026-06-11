# Research: sources/llvm-project/clang/test/Driver/msan.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/msan.c`
- Purpose: checks MemorySanitizer and KernelMemorySanitizer instrumentation presence across targets and optimization levels.
- Important configuration: emitted LLVM IR must reference `@__msan_`; with optimizations the stack `alloca` pattern changes, so checks distinguish `CHECK0` from optimized `CHECK`.
- Dependencies/integration: backend/IR generation rather than `-###`; also covers LTO and ThinLTO paths.
- Risks/study notes: architecture coverage is broad, but the core assertion is only that instrumentation remains present.
