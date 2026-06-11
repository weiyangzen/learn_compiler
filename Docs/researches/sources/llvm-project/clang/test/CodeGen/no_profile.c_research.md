# Research: sources/llvm-project/clang/test/CodeGen/no_profile.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no_profile.c`
Purpose: verifies `no_profile_instrument_function` maps to IR `noprofile` even when profile/coverage instrumentation is globally enabled.  
Important symbols/configuration: `no_instr` and `instr`; multiple instrumentation modes in `RUN` lines.  
Dependencies/integration: frontend attribute lowering must suppress all supported instrumentation schemes consistently.  
Risks/study notes: narrow but important for runtime-sensitive functions that must remain uninstrumented.
