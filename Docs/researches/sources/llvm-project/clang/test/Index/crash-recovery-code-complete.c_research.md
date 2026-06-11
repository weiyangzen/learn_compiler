# Research: sources/llvm-project/clang/test/Index/crash-recovery-code-complete.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/crash-recovery-code-complete.c`
Purpose: verifies libclang crash recovery during code completion on a remapped crashing file, including cleanup of the temporary preamble file. Risk/study: it depends on `crash-recovery`, `can-remove-opened-file`, and expects a controlled “Unable to perform code completion!” failure instead of process termination or leaked artifacts.
