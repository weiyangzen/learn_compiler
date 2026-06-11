# Research: sources/llvm-project/llvm/examples/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/CMakeLists.txt`
Purpose: top-level dispatcher for example subdirectories. Important configuration: unconditionally adds a broad example set, conditionally enables `ExceptionDemo` when EH is on and native arch is not ARM, and `ParallelJIT` when `HAVE_PTHREAD_H`. Dependencies: per-example `CMakeLists.txt`, global feature tests. Integration role: defines the visible example surface for the LLVM build. Risks: platform/feature gating means examples are not uniformly available; downstream docs/tests must tolerate that variability. Study notes: the conditionals are the only logic; everything else is subdirectory enumeration.
