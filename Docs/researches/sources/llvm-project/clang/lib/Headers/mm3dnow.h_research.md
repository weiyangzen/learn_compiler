# Research: sources/llvm-project/clang/lib/Headers/mm3dnow.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/mm3dnow.h`
Deprecated compatibility header for 3DNow!. It emits a warning unless CRT deprecation warnings are disabled, states that 3DNow intrinsics are unsupported, and only includes `<mmintrin.h>` and `<prfchwintrin.h>`. Integration role is to preserve include compatibility while steering users away from dead ISA support. Risk is only build noise and false expectations: inclusion succeeds, but functional 3DNow APIs are intentionally absent.
