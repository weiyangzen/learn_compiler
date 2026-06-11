# Research: sources/llvm-project/clang/test/Analysis/symbol-simplification-fixpoint-iteration-unreachable-code.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-fixpoint-iteration-unreachable-code.cpp`
Purpose: verifies simplification iterates to a fixpoint and can discover contradictions that make paths unreachable. `test_contradiction` deliberately needs multiple rounds after learning `b == 0`; `test_true_range_contradiction` covers a signed/unsigned comparison collapsing to an impossible `unsigned b > UINT_MAX`. Integration role: checks that simplification is iterative, not one-shot. Risk is both missed infeasibility and historical assertions when expensive checks inspect a non-fixed-point state.
