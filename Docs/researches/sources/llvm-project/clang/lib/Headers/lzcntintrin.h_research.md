# Research: sources/llvm-project/clang/lib/Headers/lzcntintrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/lzcntintrin.h`
LZCNT intrinsics for x86, included through `<x86intrin.h>` or `<immintrin.h>`. Important design detail: unlike many ISA headers, it deliberately omits a target attribute because the comment says these intrinsics map to `llvm.ctlz.*` and can be lowered safely even on non-LZCNT targets with zero handling preserved. It provides `__lzcnt16`/`__lzcnt64` macros outside MSVC compatibility mode and inline `_u32/_u64` forms. Risk is mainly cross-compiler naming differences (`_MSC_VER` branches), while integration is straightforward builtin exposure.
