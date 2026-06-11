# Research: sources/llvm-project/clang/include/clang/Basic/arm_sme.td

Source group: `group-004796-fc3404b123a2`
Grouped report: `Docs/researches/groups/group-004796-fc3404b123a2_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_sme.td`
This is Clang’s TableGen source for ARM SME ACLE intrinsics. It does not implement behavior directly; it declares the intrinsic surface that will be expanded into generated headers/builtin bindings, mapping user-facing names like `svld1_*`, `svmopa_*`, `svmla_*`, `svread_*`, `svwrite_*`, `svzero_*`, `svldr_*`, and `svstr_*` onto backend builtin identifiers such as `aarch64_sme_ld1b_horiz` or `aarch64_sme_fmla_vg1x2`.

Important symbols and configuration:
- It includes `arm_sve_sme_incl.td`, so core building blocks such as `Inst`, `MInst`, `SInst`, `ImmCheck`, merge policies, and flags are imported rather than defined here.
- The whole file sits under `let SVETargetGuard = InvalidMode`, then uses many narrower `let SMETargetGuard = ...` scopes such as `sme2`, `sme2p1`, `sme-i16i64`, `sme-f64f64`, `sme-mop4`, `sme-tmop`, `sme-f8f16`, and `sme-f8f32` to gate intrinsic availability by architectural feature.
- Reusable `multiclass` templates dominate the file: `ZALoad`, `ZAStore`, `ZARead`, `ZAWrite`, `ZAAdd`, `ZAIntOuterProd`, `MOP4`, `ZAAddSub`, `ZAWrite_VG`, `ZARead_VG`, `ZAReadz`, and related helpers compress large intrinsic families into patterned definitions.
- Operand/type encodings are heavily string-driven: signatures like `"vimPQ"`, `"viPPdd"`, `"vm2di"`, and type strings like `"c"`, `"s"`, `"iUif"`, `"m"` encode overload shapes and element types. Immediate constraints are enforced with `ImmCheck<idx, ImmCheck0_N>` and vary by slice width or lane form.
- State/side-effect flags are central to semantics: `IsStreaming`, `IsStreamingCompatible`, `IsInZA`, `IsOutZA`, `IsInOutZA`, `IsInZT0`, `IsInOutZT0`, `IsReadZA`, `IsWriteZA`, `IsLoad`, `IsStore`, and `IsOverloadNone`.

Dependencies and integration role:
- This file is the declarative bridge between ARM SME ACLE naming and Clang’s builtin machinery. Each definition binds a C intrinsic spelling to an `aarch64_sme_*` builtin name plus target gating, typing, merge behavior, and immediate validation.
- It covers both ZA tile state and ZT0 state. Visible groups include ZA loads/stores, ZA slice read/write, zeroing/counting, outer products, dot products, FMLA/FMLS and widening MLAL/MLSL families, SME2 MOP4/TMOP forms, lookup-table ZT operations, FP8 variants, and SME2p1 `readz`/zero extensions.
- Comments reveal some ABI-lowering quirks that matter to downstream codegen: some `sudot`/`sumla` builtins are intentionally mapped onto `usdot`/`usmla` forms with operand swapping rather than distinct backend entry points.

Risks and maintenance concerns:
- The file is highly repetitive and stringly-typed; a small typo in mnemonic fragments, operand encodings, builtin names, or immediate indices can silently misgenerate many intrinsics.
- `SMETargetGuard` scoping is easy to get wrong because availability changes repeatedly within the file; moving a block can accidentally broaden or narrow exposure.
- Several families reuse the same intrinsic stem across many widths and signedness combinations, so overload/type-string mismatches are a realistic regression source.
- Comments documenting operand swapping indicate non-obvious semantic remapping; changes here need extra care because the spelled intrinsic may not lower 1:1 to the builtin name.

Study notes:
- Read this file by family, not linearly: first the base slice/load/store/read/write patterns, then arithmetic families (`ZAAdd`, outer products, dot/FMLA/MLAL), then SME2/SME2p1 extensions.
- When tracing one intrinsic, inspect five fields together: public name string, operand signature string, type string, builtin name, and `ImmCheck` list.
- The fastest way to understand coverage is to compare each `multiclass` template with its `defm` instantiations; most of the file’s scale comes from width/feature expansion rather than distinct logic.
