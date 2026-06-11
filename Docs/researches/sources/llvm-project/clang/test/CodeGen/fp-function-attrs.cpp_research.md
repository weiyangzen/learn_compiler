# Research: sources/llvm-project/clang/test/CodeGen/fp-function-attrs.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-function-attrs.cpp`
Purpose: validates that function-level IR attributes reflect mixed fast-math defaults plus local pragmas. Symbols are `test_default`, `test_precise_on_pragma`, `test_reassociate_off_pragma`, and `test_contract_on_pragma`; checks verify differing instruction flags and the `"no-signed-zeros-fp-math"` function attribute. Dependencies are `-ffast-math`, `-ffp-contract=fast` and `fast-honor-pragmas`, plus pragma-to-IR attribute plumbing. Integration role is ensuring per-function attribute summaries remain conservative when inner scopes disable parts of fast math; risk is over-marking a function as globally fast when some operations are precise.
