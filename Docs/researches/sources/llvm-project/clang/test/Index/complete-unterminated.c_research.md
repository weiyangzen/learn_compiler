# Research: sources/llvm-project/clang/test/Index/complete-unterminated.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-unterminated.c`
Purpose: robustness regression for completion in files containing inactive preprocessor regions, comments, strings, chars, and macro expansions, all under `-pedantic`. Risk: the checks mostly assert absence of parser “unterminated” errors, so this file targets recovery/stability more than semantic result richness.
