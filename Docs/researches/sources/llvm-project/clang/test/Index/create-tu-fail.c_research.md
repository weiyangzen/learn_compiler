# Research: sources/llvm-project/clang/test/Index/create-tu-fail.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/create-tu-fail.c`
Purpose: regression for loading a stale/incompatible PCH after the source file contents change. Risk/study: it expects a clean “Unable to load translation unit” instead of a crash, so this is a desynchronization/failure-path stability test.
