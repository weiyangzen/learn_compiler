# Research: sources/llvm-project/clang/test/OpenMP/dispatch_messages.cpp

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/dispatch_messages.cpp`
Purpose: Negative test suite for `#pragma omp dispatch` diagnostics in C++14 with exceptions enabled, covering clause duplication, malformed expressions, and statement-shape restrictions.

Important symbols/configuration: `disp_call()` and `Obj::disp_method{1,2}` are declared with dispatch-specific `declare variant` mappings so the post-pragma statements have valid targets when syntax is otherwise correct. `testit_one` focuses on clause diagnostics for duplicate `device`, `nowait`, `novariants`, and `nocontext`, plus missing parentheses and undeclared identifiers. `testit_two` rejects `return` from within a dispatch region. `testit_three` and `testit_four` reject indirect calls, pointer-to-member calls, compound expressions, compound assignments, and loop bodies after dispatch.

Dependencies/integration role: This file validates front-end enforcement that `dispatch` is only followed by a direct target call or assignment to one, not arbitrary statements. It also covers clause parsing on the dispatch directive itself.

Risks: Exact diagnostic text is part of the test contract. The “direct call to a target function or an assignment to one” rule is exercised across many syntax forms, so any AST matcher relaxation/tightening will change multiple expectations.

Study notes: From the visible cases, dispatch currently excludes function pointers and pointer-to-member dispatch sites even when their dynamic target type is callable. The test also makes clear that `novariants` and `nocontext` are expression-bearing single-use clauses, not flags.
