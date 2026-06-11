# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p8vector.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p8vector.c`
- Purpose: broad Power8/ISA 2.07 codegen and diagnostic coverage for `altivec.h` vector builtins, especially newly overloaded 64-bit, 128-bit, VSX, and BCD-related entry points.
- Configuration: three modes are exercised via `RUN` lines: big-endian `powerpc64`, little-endian `powerpc64le`, and a negative mode with only `+altivec +vsx` to check missing-feature/ambiguity diagnostics.
- Important symbols: `test1()` is the main sweep over builtin families; helper functions cover scalarized carry/borrow ops (`test_vec_addec_*`, `test_vec_subec_*`) and decimal arithmetic intrinsics (`__bcd*` wrappers).
- Codegen patterns under test: direct IR ops (`add/sub/shl/ashr/extractelement/insertelement`), Altivec intrinsics like `@llvm.ppc.altivec.vaddcuq`, `vperm`, `vmaxsd`, and VSX intrinsics like `@llvm.ppc.vsx.xxleqv` and floating-point predicate intrinsics.
- Dependencies: `<altivec.h>` overload sets and Clang’s PowerPC builtin lowering; many checks depend on endian-specific intrinsic selection or lane interpretation (`vec_mule/mulo`, `vec_unpackh/l`, predicate scans).
- Integration role: validates that C-level builtins/macros map to the correct LLVM intrinsic or IR sequence, and that unsupported overloads stay ambiguous or undeclared under weaker feature sets.
- Risks: this file is brittle by design. It depends on exact overload resolution, exact intrinsic names, and in several places exact bitcast-based lowering. Small frontend refactors can break checks without changing semantics.
- Study notes: `vec_eqv`, `vec_nand`, and `vec_orc` show the common pattern of reinterpreting vectors through integer lanes before bitwise ops; `vec_sr` explicitly checks shift-count masking via `urem`; signed/unsigned `vec_addec` on `vector int` is scalarized rather than emitted as a native vector intrinsic.
