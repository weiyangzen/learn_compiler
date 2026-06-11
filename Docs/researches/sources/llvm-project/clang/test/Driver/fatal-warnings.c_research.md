# Research: sources/llvm-project/clang/test/Driver/fatal-warnings.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fatal-warnings.c`
Purpose: verifies `-Wa,--fatal-warnings` maps to `-massembler-fatal-warnings` and makes assembler warnings fatal. Role: assembler diagnostic escalation plumbing. Risk: integrated assembler vs driver-option passthrough mismatch.
