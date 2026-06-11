# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ssse3-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ssse3-builtins.c`
- Purpose: tests `_mm_alignr_epi8` with several immediates, covering normal cross-vector extraction, zero-fill behavior, and all-zero results.
- Key symbols/config: requires `+ssse3`; includes immediates `2`, `16`, `17`, and `32`. Lowerings are `cir.vec.shuffle` / `shufflevector`, sometimes against the second input, sometimes against `zeroinitializer`, and for `32` a direct zero vector.
- Integration/risk/study notes: this file is a compact truth table for alignr immediate semantics. The transition points at 16, 17, and 32 are the key study points because they flip between cross-input selection, zero-extended selection, and total zeroing.
