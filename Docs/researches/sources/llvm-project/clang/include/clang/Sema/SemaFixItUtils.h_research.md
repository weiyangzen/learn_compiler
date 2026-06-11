# Research: sources/llvm-project/clang/include/clang/Sema/SemaFixItUtils.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaFixItUtils.h`
- Purpose: helper utilities for generating fix-it hints for type-conversion or overload-mismatch diagnostics.
- Important symbols: `OverloadFixItKind`, `ConversionFixItGenerator`, `compareTypesSimple`, `Hints`, `NumConversionsFixed`, `Kind`, `CompareTypes`, and `tryToFixConversion`.
- Dependencies: Clang expr/type APIs, `FixItHint`, and `Sema`; stores state in `std::vector`.
- Integration role: reusable diagnostic utility, likely called from overload resolution/type-checking code to attach machine-applicable edits.
- Risks/study notes: `Kind` only records the first applied fix kind, so multi-conversion scenarios may lose detail; `CompareTypes` as a raw function pointer keeps it lightweight but limits richer policy injection.
