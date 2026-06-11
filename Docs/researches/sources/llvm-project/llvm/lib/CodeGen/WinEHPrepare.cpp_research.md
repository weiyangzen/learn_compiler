# Research: sources/llvm-project/llvm/lib/CodeGen/WinEHPrepare.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/WinEHPrepare.cpp`
- Purpose: lowers LLVM IR Windows EH into backend-oriented funclet form for scoped MSVC personalities, including funclet coloring, block cloning, PHI demotion, cleanup pruning, and state-number computation for C++ EH, SEH, and CLR EH.
- Important symbols/config: `WinEHPrepareImpl`, legacy `WinEHPrepare` pass, NPM `WinEHPreparePass`; hidden opts `disable-demotion`, `disable-cleanups`, `demote-catchswitch-only`; major helpers include `colorFunclets`, `cloneCommonBlocks`, `demotePHIsOnFunclets`, `removeImplausibleInstructions`, `calculate*StateNumbers`, and `WinEHFuncInfo::addIPToStateRange`.
- Dependencies/integration: uses IR EH constructs (`CatchSwitchInst`, `CatchPadInst`, `CleanupPadInst`, `InvokeInst`), CFG utilities (`SplitEdge`, `removeUnreachableBlocks`, `SSAUpdater`, cloning/remap helpers), and populates `WinEHFuncInfo` tables consumed later by Windows EH codegen/unwind emission.
- Risks/study notes: code is stateful and mutation-heavy; correctness depends on monochromatic funclets after cloning, careful PHI spill/load insertion, and unwind-state propagation. Several paths explicitly fatal on unsupported nested exceptional actions in cleanup funclets. Async EH support is separate and driven by module flag `eh-asynch`.
