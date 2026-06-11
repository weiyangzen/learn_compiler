# Research: sources/llvm-project/clang/test/Index/recover-bad-code-rdar_7487294.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/recover-bad-code-rdar_7487294.c`
Purpose: regression test for parser recovery and memory management around erroneous VLAs, specifically avoiding a historical double-free when reclaiming the VLA size expression. The code deliberately references undeclared `help` after declaring `int y[x * 3];`.

Important symbols/configuration: plain `%clang_cc1 -fsyntax-only`, comment explaining no `--disable-free`, and expected undeclared-identifier diagnostic. Dependencies are compiler error recovery and AST lifetime management, not libclang indexing output. Risk is subtle: this test is about not crashing or double-freeing during teardown after a syntax error.

Study notes: the VLA size expression `x * 3` is the key stimulus; the visible diagnostic is only the externally observable symptom.
