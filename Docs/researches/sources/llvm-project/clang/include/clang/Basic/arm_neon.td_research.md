# Research: sources/llvm-project/clang/include/clang/Basic/arm_neon.td

Source group: `group-004795-159e7ede6c3a`
Grouped report: `Docs/researches/groups/group-004795-159e7ede6c3a_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_neon.td`
- Purpose: the large TableGen catalogue for ARM NEON intrinsics, from which compiler interfaces and tests are generated.
- Important symbols/configuration:
  - Early `OP_*` definitions encode reusable expansion DAGs for arithmetic, lane splats, shuffles, widening/narrowing, reinterpretation, scalar-lane access, BF16, dot-product, FP8, and complex ops.
  - Intrinsics are declared with `SInst/IInst/WInst/VInst` when backed by builtins and `SOpInst/IOpInst/WOpInst/LOpInst/NoTestOpInst` when expanded through the operation DSL.
  - Extensive gating via `ArchGuard` and `TargetGuard` controls architecture/version/feature availability: `bf16`, `fullfp16`, `dotprod`, `i8mm`, `fp16fml`, `sha3`, `sm4`, `rcpc3`, `lut`, `fp8`, `v8.1a`, `v8.3a`, `v8.5a`, etc.
  - Prototype/type strings compactly encode overload families, lane forms, immediate operands, structure loads/stores, scalar/vector distinctions, and polymorphic key types.
- Dependencies: includes [`arm_neon_incl.td`](/home/sansha/Github/learn_compiler/sources/llvm-project/clang/include/clang/Basic/arm_neon_incl.td), which supplies the operation language and instruction base classes; many immediate checks come from the included immcheck layer via that file.
- Integration role: central NEON specification source for generated builtins, header declarations, availability guards, test generation, and some operator-based intrinsic expansions.
- Risks:
  - The compact type/prototype encoding is dense; a single character change can alter ABI, overload resolution, or immediate semantics across many instantiations.
  - Feature gating is pervasive and architecture-specific; A32/A64 divergence is a maintenance hotspot.
  - Some comments already document edge cases where polymorphic typing and immediate checking do not align perfectly, e.g. `VSHLL_N`.
  - Operation-based intrinsics rely on cross-intrinsic calls (`call`, `call_mangled`, `name_replace`), so renaming one family can break others indirectly.
- Study notes: treat this as two layers: reusable `OP_*` combinators first, then the intrinsic tables grouped by ISA chapter/features. For debugging generation issues, inspect the prototype/type strings together with the chosen `Inst` subclass and guards.
