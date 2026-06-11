# Research: sources/llvm-project/llvm/lib/IR/Function.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/Function.cpp`
- Purpose: major implementation file for `Function` and `Argument`, including attributes, lazy argument construction, function creation defaults, metadata-like hung-off operands, profile counts, and memory-effect helpers.
- Important symbols: `Function::createWithDefaultAttr` imports module-wide defaults like `uwtable`, frame-pointer mode, target CPU/features, return-signing attributes; `BuildLazyArguments`/`stealArgumentListFrom` manage deferred argument allocation; `hasAddressTaken` contains nuanced use filtering.
- Dependencies/integration: deeply tied to `Module`, `AttributeList`, `Intrinsic`, `MDBuilder`, `DataLayout`, `BasicBlock`, `LLVMContext`, and function-profile metadata labels.
- Risks: subclass-data bits encode multiple invariants (lazy args, GC, personality/prefix/prologue presence); hung-off operand management must stay consistent with allocation/deletion paths; `hasAddressTaken` has many “ignore” modes and subtle call/use classification.
- Study notes: study `Argument` attribute queries, `Function` constructor/intrinsic setup, `deleteBodyImpl`, `allocHungoffUselist`, and profile count metadata helpers to understand core IR object semantics.
