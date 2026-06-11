# Research: sources/llvm-project/llvm/include/llvm/CodeGen/HardwareLoops.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/HardwareLoops.h`
- Purpose: declares an IR `Function` pass for creating hardware loops, with optional forced behaviors for targets or testing.
- Important symbols: `HardwareLoopOptions` stores optional decrement, counter bitwidth, and booleans controlling force, PHI form, nested loops, and guarded loops, with fluent setters and simple boolean getters. `HardwareLoopsPass` wraps these options.
- Dependencies: only new-PM IR pass infrastructure is visible here.
- Integration role: configurable loop-lowering/formation pass that likely runs before backend lowering so targets with hardware loop support can exploit structured loop constructs.
- Risks/invariants: options are `std::optional`, so unset vs false is meaningful. Force knobs can override normal profitability or legality checks in the implementation.
- Study notes: the header exposes policy, not mechanics; focus on how pass pipelines construct `HardwareLoopOptions` and where forced flags are used.
