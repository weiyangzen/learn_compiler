# Research: sources/llvm-project/llvm/include/llvm/IR/GenericFloatingPointPredicateUtils.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GenericFloatingPointPredicateUtils.h`
Purpose: template utilities to reason about floating-point compare predicates in terms of `llvm.is.fpclass`-style class masks and floating-point mode details.

Important symbols/configuration: `GenericFloatingPointPredicateUtils<ContextT>` exposes `fcmpToClassTest()` and `fcmpImpliesClass()` overloads that derive tested values plus true/false `FPClassTest` masks from `fcmp` predicates against constants or class sets. Helpers consult denormal mode, match constant floats, and optionally look through `fabs`.

Dependencies/integration: pulls in `APFloat`, `FloatingPointMode`, `Instructions.h`, and uses context-specific `ValueRefT`/`FunctionT`. Intended for generic IR-like analyses/folds rather than concrete IR only.

Risks: logic is intentionally partial; many cases return `{Invalid, fcAllFlags, fcAllFlags}` when exact reasoning is unavailable. Results depend on denormal handling and source transformations like `fabs`, so using the helpers without matching the intended mode/source assumptions can miscompile.

Study notes: this file is a classification engine, not a simplifier by itself. The useful mental split is exact class-test recognition vs weaker implication masks.
