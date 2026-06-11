# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/CSpecialSymbolMap.inc

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/CSpecialSymbolMap.inc`
Hand-curated supplemental C symbol-to-header mappings used when generation cannot infer them. Visible entries mostly cover ambiguous `size_t` ownership across multiple headers and integer-constant macros like `INT8_C`/`UINTMAX_C` from `<stdint.h>`. It integrates by inclusion into `StandardLibrary.cpp`’s generated tables. Risk is maintenance drift: manual entries must stay grouped and consistent with generated data to preserve duplicate-handling assumptions.
