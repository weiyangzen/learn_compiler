# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init.c`
Purpose: Similar to the previous file, but with parenthesized scalar expressions in casts.

Important symbols/configuration: Same vector-bool/pixel globals and same compatibility modes; function `test_vector_bool_pixel_init`.

Dependencies: Altivec/VSX plus source-compat mode handling.

Integration role: Shows that `mixed` accepts these as lane-0 initialization with remaining zeros, `xl` splats, and `gcc` rejects them.

Risks: Semantics differ by mode and by constant vs variable operand. IR shape reflects those mode-specific semantics.

Study notes: This file is useful to compare with the no-parentheses version: the syntax alone changes acceptance and initialization strategy.
