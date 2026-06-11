# Research: sources/llvm-project/llvm/include/llvm/IR/FMF.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/FMF.h`
Purpose: defines compact storage and manipulation of floating-point fast-math flags.

Important symbols/configuration: `FastMathFlags` stores seven bits: reassoc, no-nans, no-infs, no-signed-zeros, reciprocal, contract, approx-func. `AllFlagsMask` and `getFast()` represent full “fast” mode. There are per-flag getters/setters, bitwise combination operators, `print()`, plus specialized combiners `intersectRewrite()` and `unionValue()`.

Dependencies/integration: used by FP-producing IR instructions and constrained-FP helpers; comments note it must fit into `Value::SubclassOptionalData`, which is the storage constraint.

Risks: the storage budget is exhausted; extending FMF semantics requires representation changes. The helper combiners intentionally preserve only subsets of flags, so using plain `|`/`&` vs semantic combiners changes meaning.

Study notes: distinguish rewrite permissions (`AllowReassoc`, `AllowReciprocal`, `AllowContract`, `ApproxFunc`) from value facts (`NoNaNs`, `NoInfs`, `NoSignedZeros`); LLVM treats them differently during transforms.
