# Research: sources/llvm-project/clang/test/CodeGen/AArch64/mixed-target-attributes.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/mixed-target-attributes.c`
- Purpose: tests AArch64 function multiversioning lowering with `target_version` and `target_clones`, including default selection, ifunc generation, and resolver logic; also checks the `-fmv` disabled case.
- Important symbols/configuration: guarded `implicit_default` set under `__HAVE_FUNCTION_MULTI_VERSIONING`; always-present `explicit_default`; declaration-only `unused_version_declarations`; `default_def_with_version_decls`; callers `foo` and `bar`.
- Dependencies: run lines vary `-target-feature -v9.5a` and `-target-feature -fmv`; expected globals include external `@__aarch64_cpu_features`, weak ODR ifuncs, and resolver functions calling `@__init_cpu_features_resolver()`.
- Integration role: covers frontend cloning/mangling (`.default`, `._Mjscvt`, `._Mdotprod`, `._Mlse`, `._Mrdm`) and resolver emission order based on CPU feature bits.
- Risks: tightly coupled to exact feature-bit masks, mangling spellings, and ifunc strategy; even changing version priority would invalidate the resolver branch order.
- Study notes: useful for understanding Clang’s AArch64 FMV model. The `CHECK-NOFMV` mode shows degradation to ordinary single definitions when multiversioning support is disabled.
