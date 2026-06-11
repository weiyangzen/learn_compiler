# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMasking.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMasking.cpp`
- Purpose: post-RA machine pass that folds common EXEC save/restore/control-flow masking sequences into more direct AMDGPU instructions, mainly `*_SAVEEXEC`, `VCMPX`, and simplified XOR/OR forms.
- Important symbols: helper recognizers `isCopyFromExec`, `isCopyToExec`, `isLogicalOpOnExec`, `getSaveExecOp`; structural cleanup via `removeTerminatorBit()` / `fixTerminators()`; dataflow checks via `findInstrBackwards()`, `isRegisterInUseBetween()`, `isRegisterInUseAfter()`.
- Main transforms:
  - `copy exec` + logical op + `copy -> exec` into `S_*_SAVEEXEC_*`.
  - `v_cmp` + `s_and_saveexec` into `s_mov` + `v_cmpx` on GFX10.3+ when liveness and kill-flag constraints hold.
  - `s_or_saveexec` + `s_xor exec, exec, saved` into `s_andn2_saveexec`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, `LiveRegUnits`, and `AMDGPU::LaneMaskConstants` to abstract wave32/wave64 EXEC/VCC opcode/register details.
- Integration role: late peephole cleanup after control-flow lowering and register allocation. It preserves CFG analyses and has both legacy and new-PM entry points.
- Risks/study notes: correctness depends on tight local pattern windows and conservative liveness checks. Kill-flag repair is explicit because moving/removing compare/saveexec instructions can invalidate verifier assumptions. Terminator-bit stripping exists because some pseudo-terminators were introduced earlier only to steer spill placement.
