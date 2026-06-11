# Research: sources/llvm-project/llvm/lib/CodeGen/ExpandIRInsts.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ExpandIRInsts.cpp`
- Purpose: IR-level legalization/expansion pass for large-width fp/int conversions, `frem`, and oversized div/rem operations when targets cannot lower them directly.
- Important symbols/config: CLI knobs `expand-fp-convert-bits` and `expand-div-rem-bits`; helpers `expandPow2DivRem`, `expandFPToI`, `expandIToFP`, `scalarize`; `FRemExpander` builds exact or approximate `frem` sequences, including loop-based remainder computation.
- Dependencies: uses `TargetLowering` legality queries, `LibcallLoweringInfo`, `IntegerDivision` helpers, `AssumptionCache`, `SimplifyQuery`, `IRBuilder`, and module/function pass plumbing for both PMs.
- Integration role: `runImpl()` scans instructions, scalarizes fixed vectors if needed, and expands worklist items late in IR before codegen; new-PM pass requires `LibcallLoweringModuleAnalysis`, legacy pass requires `LibcallLoweringInfoWrapper`.
- Risks: scalable vectors are explicitly unsupported; many expansions synthesize CFG and depend on poison/undef handling via `freeze`; comments note incomplete vector power-of-two handling and some fp16/bfloat16/x86_fp80 workarounds.
- Study notes: the pass mixes three styles of lowering: direct algebraic rewrites (`expandPow2DivRem`), compiler-rt-like control-flow synthesis (`expandFPToI`/`expandIToFP`), and intrinsic-driven math expansion (`FRemExpander`).
