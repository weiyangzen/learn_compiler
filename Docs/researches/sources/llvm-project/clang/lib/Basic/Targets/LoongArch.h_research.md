# Research: sources/llvm-project/clang/lib/Basic/Targets/LoongArch.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/LoongArch.h`
Declares `LoongArchTargetInfo` plus 32/64-bit subclasses, and stores frontend state for ABI, CPU, and per-feature booleans (`HasFeatureLSX`, `HasFeatureLASX`, `HasFeatureLAMCAS`, etc.). The constructors establish default type/layout policy, long double and bfloat16 formats, `MCountName`, and ABI defaults (`ilp32d`/`lp64d`), while subclasses specialize accepted ABI strings and max atomic widths. Integration role is the persistent state queried by the rest of Clang; study notes: ABI defaults are explicitly marked TODO, and many semantics depend on these booleans being set before layout/macro queries.
