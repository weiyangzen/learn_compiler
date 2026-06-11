# Research: sources/llvm-project/llvm/lib/CodeGen/MachineSizeOpts.cpp

Source group: `group-006295-18af291c5a5d`
Grouped report: `Docs/researches/groups/group-006295-18af291c5a5d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineSizeOpts.cpp`
- Purpose: small adapter layer exposing MIR-facing `shouldOptimizeForSize` queries for `MachineFunction` and `MachineBasicBlock`.
- Important symbols/configuration: forwards to shared PGSO helpers via `shouldFuncOptimizeForSizeImpl` / `shouldOptimizeForSizeImpl`; honors front-end `optsize` first, then profile-guided size optimization policy. Uses external command-line knobs such as `EnablePGSO`, `ForcePGSO`, and PGSO cutoffs declared elsewhere.
- Dependencies: includes `MachineSizeOpts.h`, `MBFIWrapper.h`, `ProfileSummaryInfo`, and `MachineBlockFrequencyInfo`. One overload accepts `MBFIWrapper` instead of raw MBFI and extracts block frequency from it.
- Integration role: provides a consistent MIR-side API for passes like `MachineSink` to bias heuristics toward size-sensitive behavior without duplicating PGSO logic.
- Risks: very thin file; behavior is mostly defined elsewhere. The wrapper overload returns `false` when `MBFIWrapper` is missing unless `optsize` is set, so callers must know whether profile data is optional.
- Study notes: useful mainly as a call-site anchor; the real heuristic policy is outside this file.
