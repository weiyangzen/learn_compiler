# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchBase.def

Source group: `group-004784-1f90726eb82d`
Grouped report: `Docs/researches/groups/group-004784-1f90726eb82d_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchBase.def`
Purpose: macro-based builtin list for core LoongArch scalar/system intrinsics, covering cache ops, barriers, CSR/IOCSR access, TLB-related helpers, CRC ops, and reciprocal-estimate floating-point helpers.

Important symbols/configuration:
- Every entry is `TARGET_BUILTIN(name, type, attrs, feature)`.
- Type strings are Clang builtin encodings such as `vWiUWiWi`; they carry return type, argument types, width, and immediacy information compactly.
- Attributes are uniformly `"nc"` in the visible file.
- Feature gating uses strings like `""`, `"64bit"`, `"f"`, `"d,frecipe"`.

Dependencies and integration role:
- The file is designed for textual inclusion by code that defines `BUILTIN`/`TARGET_BUILTIN`; it is a data source, not standalone code.
- Feature tags must match LoongArch target-feature plumbing elsewhere so Clang can expose the builtin only when legal.

Risks:
- The type encoding is opaque; mistakes are hard to review visually and directly affect call typing and constant-immediate constraints.
- Some operations are 64-bit-only duplicates of 32-bit forms; mismatched gating between `_w` and `_d` variants would be easy to miss.
- Combined feature tags like `"d,frecipe"` imply multi-feature requirements that downstream consumers must parse consistently.

Study notes:
- The file is small and structured by operation family, so it is a good entry point for understanding Clang’s LoongArch builtin style before reading the much larger LASX file.
- The visible builtins are mostly privileged/system-facing rather than vector/SIMD-facing.
