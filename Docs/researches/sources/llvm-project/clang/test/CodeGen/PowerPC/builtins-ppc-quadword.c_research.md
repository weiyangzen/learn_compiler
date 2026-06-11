# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword.c`
- Purpose: main Power8 quadword builtin test for explicit vector `signed/unsigned __int128` support, including positive codegen on 64-bit and negative diagnostics on unsupported 32-bit targets.
- Configuration: BE and LE 64-bit PowerPC with `+power8-vector +isa-v207-instructions`, plus a failing 32-bit Altivec-only run.
- Important symbols: quadword globals `vlll/vulll`, result globals, scalar/pointer parameters, and monolithic `test1()`.
- Codegen patterns under test: `<1 x i128>` `add/sub`, Altivec quadword intrinsics (`vaddcuq`, `vaddeuqm`, `vaddecuq`, `vsubcuq`, `vsubeuqm`, `vsubecuq`), byte-reverse via `vperm`, and generic vector load/store for `vec_xl*`/`vec_xst*`.
- Dependencies: `<altivec.h>` overloads plus target support for source-level `__int128`.
- Integration role: regression coverage for the explicit `vector __int128` API surface and its diagnostics when the underlying scalar type is unavailable.
- Risks: many negative checks are exact error strings and some have apparent typo prefixes (`KCHECK-PPC`, `CHECK_PPC`), so maintenance needs care. Ambiguity diagnostics are heavily coupled to header overload sets.
- Study notes: this file complements `quadword-noi128.c` by showing the explicit `__int128` spelling. `vec_revb` is notable because it checks a constant shuffle-mask materialization rather than a dedicated quadword intrinsic.
