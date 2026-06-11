# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64LowerHomogeneousPrologEpilog.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64LowerHomogeneousPrologEpilog.cpp`
- Purpose: lowers `HOM_Prolog`/`HOM_Epilog` pseudos into either explicit save/restore sequences or outlined helper calls/functions for homogeneous prologue/epilogue handling.
- Important symbols/config: `FrameHelperSizeThreshold` decides when outlining is worthwhile. `AArch64LowerHomogeneousPrologEpilogImpl` walks all machine functions in a module. `FrameHelperType` distinguishes prolog, prolog-with-frame-setup, epilog, and epilog-tail helpers. `getFrameHelperName`, `createFrameHelperMachineFunction`, and `getOrCreateFrameHelper` synthesize helper functions on demand.
- Dependencies: uses `MachineModuleInfo` because it creates real IR `Function`s plus corresponding `MachineFunction`s; relies on `AArch64InstrInfo`, `AArch64InstPrinter` for helper naming, and raw `BuildMI` emission of `STP/STR`, `LDP/LDR`, `BL`, `TCRETURNdi`, `RET`, `ADDXri`.
- Integration role: module-level lowering pass that bridges pseudo-MIR and final frame code shape. It preserves `MachineModuleInfo` and operates before final assembly emission so generated helper functions become regular codegen artifacts.
- Risks: helper eligibility is intentionally narrow. It refuses many cases: no `LR` save, live `X16` across epilog helpers, missing trailing `RET_ReallyLR` for tail helpers, small save/restore sequences, and some unpaired-reg assumptions are only guarded by asserts. The pass also depends on implicit operands/defs being copied correctly from pseudos.
- Study notes: `lowerProlog` and `lowerEpilog` are the core. The helper code layout is visible in comments and in `emitStore`/`emitLoad`; these helpers are a good entry point for understanding stack layout conventions and how FP/LR handling is split between caller site and outlined routine.
