# Research: sources/llvm-project/clang/test/Analysis/security-syntax-checks-no-emit.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/security-syntax-checks-no-emit.c`
Purpose: negative test proving Linux suppresses insecure-randomness syntax checks that depend on Apple APIs like `arc4random`. Important symbols are declared random-family functions and `test_rand()` with only `no-warning` expectations. Integration role is platform filtering for `security.insecureAPI`; risk is accidental checker broadening across targets.
