# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMParallelDSP.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMParallelDSP.cpp`
- Purpose: IR-level pattern-matching pass that recognizes narrow multiply-accumulate reductions and rewrites them to ARM DSP ACLE intrinsics such as `arm_smlad`, `arm_smladx`, `arm_smlald`, `arm_smlaldx`.
- Important symbols/config:
  - Stats/knobs: `NumSMLAD`, `disable-arm-parallel-dsp`, `arm-parallel-dsp-load-limit`.
  - Core model types: `MulCandidate`, `Reduction`, `WidenedLoad`.
  - Major methods: `RecordMemoryOps`, `Search`, `CreateParallelPairs`, `CreateWideLoad`, `InsertParallelMACs`, `MatchSMLAD`.
  - Only handles sign-extended narrow loads; comments mention future i8/zero-extend work.
- Dependencies:
  - Uses LLVM IR analyses: `ScalarEvolution`, `AliasAnalysis`, `DominatorTree`, `TargetLibraryInfo`, `TargetPassConfig`.
  - Depends on ARM subtarget properties: unaligned memory allowed, DSP extension enabled, little-endian only.
  - Uses `isConsecutiveAccess` and IRBuilder-based intrinsic insertion.
- Integration role:
  - Function pass operating before instruction selection; it creates target intrinsics instead of machine instructions directly.
  - Widens paired scalar loads into one i32 load and reconstructs original halfwords with shifts/trunc/sext before replacing the reduction root.
- Risks:
  - Strong preconditions: load pairing, alias safety, domination/motion legality, endian assumption, and simple load-use shapes.
  - Only load-based narrow sequences are supported; constants/invariants are mentioned in comments but not implemented here.
  - Rewrites depend on preserving original alignment when widening to avoid illegal later `ldrd` formation.
- Study notes:
  - The flow is: find candidate loads -> discover add/mul reduction tree -> pair muls based on consecutive load pairs -> widen loads -> replace chain with intrinsic calls plus leftover scalar accumulation.
  - Exchange handling is encoded by pairing order and choosing `smladx`/`smlaldx`.
