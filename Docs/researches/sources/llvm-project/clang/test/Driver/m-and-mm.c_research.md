# Research: sources/llvm-project/clang/test/Driver/m-and-mm.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/m-and-mm.c`
Purpose: tests dependency-file generation for `-M` and `-MM`, especially warning suppression, target naming, and how `-o` affects dependency output when `-MD/-MMD` are or are not present. The embedded `#warning` intentionally proves that `-M/-MM` suppress diagnostics in output. Integration role: preserves makefile dependency semantics in the driver/frontend boundary. Study note: suffix rules for `.d` are explicit here.
