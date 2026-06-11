# Research: sources/llvm-project/clang/test/CodeGen/regparm-struct.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regparm-struct.c`
Purpose: exhaustively checks i386 `regparm(3)` lowering for structs/scalars of different sizes and field mixes. Important symbols are `f1`-`f18` and struct families `s1`-`s13`, covering one-word structs, split multiword structs, float-containing structs, doubles, sret returns, and nested structs. Dependencies are plain cc1 + `FileCheck`; integration role is to lock the rule that small aggregates may decompose into register parameters while larger/misaligned cases spill or use byval/sret. Risk/study notes: this is ABI-sensitive around field retyping/coercion, especially floats packed into integer registers and sret placement for aggregate returns.
