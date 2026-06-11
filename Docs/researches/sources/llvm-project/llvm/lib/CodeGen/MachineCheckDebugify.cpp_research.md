# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCheckDebugify.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCheckDebugify.cpp`
- Purpose: verifies MIR debugify output by checking that synthetic line locations and variables injected earlier are still present after codegen passes.
- Important symbols/config: module pass `CheckDebugMachineModule`; metadata contract `llvm.mir.debugify` with exactly two operands (`NumLines`, `NumVars`); tracks missing entries with `BitVector`.
- Dependencies: uses `MachineModuleInfoWrapperPass` to reach `MachineFunction`s, and inspects `DebugLoc` plus `DILocalVariable` on machine instructions.
- Integration role: purely diagnostic validation pass; prints warnings per missing line/variable and a final `PASS`/`FAIL`.
- Risks: assumes debugify variable names are numeric strings, ignores `DBG_INSTR_REF`, and treats missing/empty `DebugLoc` as warnings rather than hard verifier failures.
- Study notes: it skips `dbg_value` when checking line coverage, but only `dbg_value` contributes variable coverage, so line and variable integrity are validated via separate scans.
