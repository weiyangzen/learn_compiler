# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMPassRegistry.def

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMPassRegistry.def`
- Purpose: new-pass-manager style registry fragment listing ARM machine-function passes available from this subset.
- Important symbols/config:
  - Registers `"arm-ldst-opt"` -> `ARMLoadStoreOptPass()`
  - Registers `"arm-prera-ldst-opt"` -> `ARMPreAllocLoadStoreOptPass()`
  - Macro structure supports `MODULE_PASS`, `FUNCTION_PASS`, `MACHINE_FUNCTION_PASS`.
- Dependencies:
  - Included by pass-registration code that defines those macros.
- Integration role:
  - This file is the hook that exposes these passes to pass builders/registration machinery.
- Risks:
  - Registry is incomplete relative to all files shown here; only the load/store passes are registered in this fragment.
  - File banner/comments are copy-pasted from AArch64 and do not match contents, which is a maintenance/documentation hazard.
- Study notes:
  - The file is declarative only; behavior comes from constructors in the corresponding pass implementations.
