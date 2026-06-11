# Research: sources/llvm-project/llvm/examples/SpeculativeJIT/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/SpeculativeJIT/CMakeLists.txt`
Purpose: builds the Orc speculative-compilation example only when LLVM threads are enabled.
Important symbols/configuration: `LLVM_LINK_COMPONENTS` adds `OrcTargetProcess`, `Analysis`, `Passes`; guarded by `if(LLVM_ENABLE_THREADS)`.
Dependencies: requires threaded runtime support and a broader Orc stack than simpler samples.
Integration role: expresses that speculation support is thread-dependent and uses target-process/runtime utilities beyond plain `OrcJIT`.
Risks: build disappears entirely on non-threaded LLVM configs, so downstream scripts must tolerate absent target.
Study notes: `Analysis`/`Passes` hint that heuristics or IR analysis drive speculative compilation.
