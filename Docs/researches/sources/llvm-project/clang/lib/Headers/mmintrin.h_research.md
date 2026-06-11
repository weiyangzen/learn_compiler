# Research: sources/llvm-project/clang/lib/Headers/mmintrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/mmintrin.h`
Foundational MMX header for x86/x86_64. It defines `__m64` plus internal vector types, some SSE2 helper types/macros (`__m128i`, `__trunc64`, `__zext128`), then implements many MMX intrinsics as inline wrappers over vector operations or 128-bit builtins truncated back to 64 bits; it ends with legacy `_m_*` aliases. Integration role is notable: Clang often reuses SSE2-width builtins and shuffle helpers to implement MMX semantics instead of exposing standalone low-level code paths. Risks include architecture restriction, MMX/x87 state interaction (`_mm_empty` matters), and the subtle signed-char issue explicitly handled in `_mm_cmpgt_pi8`. Study note: this file is a good example of how Clang headers express ISA semantics in portable vector IR-friendly form, not just one builtin per mnemonic.
