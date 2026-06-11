# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelLowering.cpp

Source group: `group-006510-8128fcda2dd3`
Grouped report: `Docs/researches/groups/group-006510-8128fcda2dd3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelLowering.cpp`

Purpose: target lowering for Hexagon from LLVM IR / generic SelectionDAG nodes into Hexagon-specific DAG forms. It defines calling-convention behavior, legalize/custom-lower rules, vector/scalar lowering, address/TLS lowering, atomics, inline asm handling, and DAG combines. It is the main policy file deciding which operations become HexagonISD or stay generic.

Important symbols/configuration:
- Command-line knobs: `EmitJumpTables`, `EnableHexSDNodeSched`, `MinimumJumpTables`, `ConstantLoadsToImm`, `AlignLoads`, `DisableArgsMinAlignment`.
- Calling convention helpers:
  - `CC_SkipOdd` adjusts register assignment to preserve even alignment.
  - `getVectorTypeBreakdownForCallingConv`, `handleMaskRegisterForCallingConv`, `getRegisterTypeForCallingConv` special-case `i1` vectors and HVX predicate/vector calling convention pieces.
  - `LowerFormalArguments`, `LowerCall`, `LowerCallResult`, `LowerReturn`, `CanLowerReturn` implement Hexagon/HVX call ABI behavior, including musl-specific varargs handling.
- Lowering entry points for many custom nodes: `LowerVECTOR_SHUFFLE`, `LowerVECTOR_SHIFT`, `LowerBUILD_VECTOR`, `LowerEXTRACT_*`, `LowerINSERT_*`, `LowerBITCAST`, `LowerLoad`, `LowerStore`, `LowerGlobalTLSAddress`, `LowerGLOBALADDRESS`, `LowerConstantPool`, `LowerJumpTable`, `LowerVASTART`, `LowerVACOPY`, `LowerEH_RETURN`, `LowerSETCC`, `LowerVSELECT`, `LowerPREFETCH`, `LowerINLINEASM`, `LowerUAddSubO`, `LowerUAddSubOCarry`.
- Constructor `HexagonTargetLowering::HexagonTargetLowering(...)` is the core configuration block: it registers classes, action tables, promotion/expansion/custom rules, indexed load/store legality, vector preferences, DAG combine hooks, and HVX lowering initialization.
- Small-vector/non-HVX vector helpers: `buildVector32`, `buildVector64`, `extractVector`, `insertVector`, predicate expansion/contraction, `getCombine`, `appendUndef`, `getZero`.
- Alignment and memory helpers: `validateConstPtrAlignment`, `replaceMemWithUndef`, `LowerUnalignedLoad`, `shouldReduceLoadWidth`, `allowsMemoryAccess*`, `getPostIndexedAddressParts`.
- DAG combine and legalization support: `PerformDAGCombine`, `ReplaceNodeResults`, `LowerOperation`, `LowerOperationWrapper`, `getPreferredVectorAction`, `getCustomOperationAction`.

Dependencies:
- Broadly depends on Hexagon backend components: `HexagonSubtarget`, `HexagonTargetMachine`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `HexagonTargetObjectFile`, Hexagon-generated calling-convention tables, and HVX-specific helpers initialized via `initializeHVXLowering()`.
- Relies on SelectionDAG/TargetLowering framework contracts for legality, lowering, type expansion, and memoperand semantics.
- Uses LLVM IR constructs directly for TLS, inline asm, atomics, diagnostics, and intrinsic classification.
- Some behavior is subtarget-conditional: `useHVXOps`, `useHVX64BOps`, `useHVX128BOps`, `hasV60Ops`, `hasV66Ops`, `hasV67Ops`, `isEnvironmentMusl`, `useSmallData`, `useLongCalls`.

Integration role:
- This is the backend’s main bridge from LLVM DAG semantics to Hexagon-specific DAG and ABI conventions.
- It prepares HVX nodes for the dedicated selector in `HexagonISelDAGToDAGHVX.cpp` by marking HVX ops legal/custom and routing HVX lowering through `LowerHvxOperation`, `LowerHvxOperationWrapper`, `ReplaceHvxNodeResults`, `PerformHvxDAGCombine`, `initializeHVXLowering`.
- It also ensures non-HVX vectors and scalar operations use either native Hexagon instructions or controlled expansions, rather than generic lowering that might miss target-specific opportunities.
- Calling-convention and varargs logic here determine frame layout and live-ins that later passes assume.

Risks:
- Large policy surface: small changes in action tables or ABI handling can cause broad regressions in legality, calling convention correctness, or codegen shape.
- Musl varargs handling is special and stateful (`FirstVarArgSavedReg`, saved-area frame indices); easy place for ABI breakage.
- Predicate/bool-vector lowering is subtle: legal predicate registers carry replicated bits, so conversions through `P2D`, `D2P`, `C2_tfrpr`, `C2_tfrrp`, and `expandPredicate`/`contractPredicate` must stay consistent.
- Unaligned load/store handling can replace accesses with traps for constant misalignment and may synthesize wider loads plus `VALIGN`; correctness depends on memoperand alignment/range assumptions.
- `LowerVECTOR_SHUFFLE` only handles small non-HVX vectors with hardcoded byte-mask patterns; unsupported shape falls back to generic expansion, which may be correct but less efficient.
- Tail-call eligibility is intentionally conservative and also constrained later by stack-passed arguments; behavior may surprise if only reading the early predicate.
- TLS lowering is split across static/PIC and several TLS models; relocation flag mistakes would be target-ABI bugs.

Study notes:
- Start with the constructor to understand what the backend treats as legal, custom, promoted, or expanded. That explains almost every later lowering path.
- For vector support, separate two worlds:
  - non-HVX small vectors handled locally in this file;
  - HVX vectors delegated to HVX-specific helpers and selector code.
- Predicate vectors (`v2i1/v4i1/v8i1`) are not ordinary packed bitvectors semantically; study `extractVectorPred`, `insertVectorPred`, `expandPredicate`, `contractPredicate`, and the calling-convention mask helpers together.
- The load/store path is worth tracing end-to-end: `LowerLoad`/`LowerStore` -> alignment validation -> `LowerUnalignedLoad` or store expansion -> later indexed/legal memory selection.
- `LowerOperation` and `PerformDAGCombine` are the best maps of active custom behavior.
- The file includes several usability-oriented diagnostics and canonicalizations, not just instruction selection: misaligned constant-address traps, LR-clobber detection in inline asm, load-width reduction restrictions for small-data globals.
