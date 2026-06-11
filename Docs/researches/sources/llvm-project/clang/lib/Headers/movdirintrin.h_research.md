# Research: sources/llvm-project/clang/lib/Headers/movdirintrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/movdirintrin.h`
X86 MOVDIRI/MOVDIR64B intrinsic header, included through x86/immintrin umbrellas. It exposes `_directstoreu_u32`, x86_64-only `_directstoreu_u64`, and `_movdir64b`, each with per-function target attributes (`movdiri` or `movdir64b`) and direct builtin lowering. Important visible constraint: `_movdir64b` requires the destination parameter to carry `align_value(64)`, matching the comment that the destination must be 64-byte aligned and the store is atomic. Risk is misuse of alignment/ISA prerequisites; integration is a precise binding to special direct-store instructions.
