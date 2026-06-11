# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScalarFuncs.def

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScalarFuncs.def`
Purpose: macro-driven data table mapping scalar libm entry points to IBM MASS scalar library symbols, for PowerPC-targeted lowering/optimization. Important configuration: expansion is controlled by `TLI_DEFINE_SCALAR_MASS_FUNCS` / `TLI_DEFINE_SCALAR_MASS_FUNC`, then the file undefines them to avoid leakage; entries include both standard names and `__*_finite` aliases. Integration role: intended to be included by code building lookup tables, with a comment pointing at `PPCISelLowing` handling of LLVM intrinsics separately. Risk/study note: it is pure data, but correctness depends on exact symbol spellings and inclusion discipline; typo or target/library drift would silently mis-map calls.
