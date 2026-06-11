# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsageGadgets.def

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsageGadgets.def`
- Purpose: X-macro inventory of “gadgets” recognized by unsafe-buffer analysis.
- Important symbols: separates `WARNING_GADGET`, `WARNING_OPTIONAL_GADGET`, and `FIXABLE_GADGET`; enumerates concrete pointer/buffer usage patterns such as arithmetic, array subscripting, libc calls, dereference, pointer init, and pointer-to-pointer assignment.
- Dependencies/integration: intended for repeated inclusion with different macro definitions to generate enums/registries/dispatch tables elsewhere.
- Risks/study notes: names are the stable contract between matcher logic and reporting/fix generation; optional warning gadgets imply per-flag enablement elsewhere.
