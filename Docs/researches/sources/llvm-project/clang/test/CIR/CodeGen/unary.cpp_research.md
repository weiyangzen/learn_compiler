# Research: sources/llvm-project/clang/test/CIR/CodeGen/unary.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/unary.cpp`
Purpose: large coverage test for unary operator lowering in CIR, CIR->LLVM, and classic CodeGen across integer, floating, `_Float16`, char-promotion, increment/decrement, bitwise/logical not, and vector-like promotion-sensitive cases.

Important symbols/configuration: functions `up0`, `um0`, `un0`, `inc*`, `dec*`, `fp*`, `fp16*`, `chars`, `test_logical_not`, `f16NestedUPlus`, `f16NestedUMinus`. Core CIR ops are `cir.minus`, `cir.not`, `cir.inc`, `cir.dec`, and casts such as `integral`, `floating`, `int_to_bool`, `float_to_bool`, `ptr_to_bool`, `bool_to_int`, `bool_to_float`.

Dependencies/integration: shows how CIR preserves source-level operator categories while LLVM canonicalizes to `sub`, `xor`, `fneg`, `fadd`, `icmp`, `fcmp`, `zext`, `uitofp`, `fpext`, and `fptrunc`. The file also cross-checks OGCG differences in emitted patterns.

Risks/study notes: the subtle areas are overflow flags and promotions. `char` increment/decrement intentionally avoid `nsw`; `_Float16` unary ops promote to `float` and truncate back; logical not on different source types becomes a bool conversion plus xor-not. The post-inc/post-dec tests also pin evaluation order by checking old-value capture before store-back.
