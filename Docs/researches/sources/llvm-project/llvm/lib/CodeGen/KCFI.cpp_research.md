# Research: sources/llvm-project/llvm/lib/CodeGen/KCFI.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/KCFI.cpp`
- Purpose: machine pass lowering KCFI indirect-call checks by inserting target-specific machine instructions before indirect calls carrying a CFI type.
- Important symbols: `KCFI::run()` gates on module flag `"kcfi"` and scans machine instructions; `emitCheck()` calls `TargetLowering::EmitKCFICheck`, clears the original call’s CFI type, and bundles check+call.
- Dependencies: requires `TargetInstrInfo`, `TargetLowering`, machine bundling utilities, and module flags from IR `Module`.
- Integration role: late machine-level hardening pass. It delegates the architecture-specific check sequence entirely to the backend and then freezes the pair via bundling to avoid later accidental separation/modification.
- Risks: bundled calls are only supported if the call is the first instruction in the bundle; otherwise the pass reports a fatal error. Correctness also depends on targets unfolding memory operands as needed inside `EmitKCFICheck`.
- Study notes: the pass itself is small; most semantics live in the target hook and the `CFIType` metadata already attached to the machine call.
