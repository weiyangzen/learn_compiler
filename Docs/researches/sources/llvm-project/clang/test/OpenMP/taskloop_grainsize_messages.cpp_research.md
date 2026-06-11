# Research: sources/llvm-project/clang/test/OpenMP/taskloop_grainsize_messages.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_grainsize_messages.cpp`
- Purpose: Diagnostics test for `grainsize` on `taskloop`.
- Important symbols/configuration: template and non-template cases cover missing/empty expressions, malformed syntax, duplicate `grainsize`, invalid identifiers/types, non-positive values, and mutual exclusivity with `num_tasks`.
- Dependencies: OpenMP clause parsing, integer constant/value validation, clause compatibility checking.
- Integration role: Ensures `grainsize` is parsed as a single strictly positive integer expression and that semantic exclusivity with `num_tasks` is enforced.
- Risks: Parser recovery changes can alter where the mutual-exclusion or positivity diagnostics land; otherwise this file is relatively straightforward.
- Study notes: This file shows that `grainsize` need not be constant, only positive; constant-expression enforcement is not the core requirement here.
