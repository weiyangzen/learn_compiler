# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SRLTDefineSuperRegs.cpp

Source group: `group-006409-819591b87356`
Grouped report: `Docs/researches/groups/group-006409-819591b87356_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SRLTDefineSuperRegs.cpp`
Purpose: MachineFunction pass that repairs AArch64 partial-register semantics when SubRegister Liveness Tracking is enabled by adding post-regalloc implicit-defs for the widest enclosing physical register. Example: a `w0` def also gets implicit-def `x0`, reflecting zeroing of upper bits.

Important symbols/configuration:
- Pass type: `AArch64SRLTDefineSuperRegs : MachineFunctionPass`, registered as `aarch64-srlt-define-superregs`.
- Entry points: `runOnMachineFunction`, helper `getWidestSuperReg`.
- Preserves CFG, `MachineLoopInfo`, and dominators; expects post-SSA, post-virtreg-rewrite MIR.
- `getWidestSuperReg` computes a suitable widest super-register by inspecting register units, rejecting:
  - SVE-only `Q*_HI` units when SVE/streaming SVE is unavailable.
  - Candidates with non-artificial units outside the original register or outside the allowed base-unit set, which filters out tuple-like supers.
- `runOnMachineFunction` builds:
  - `RequiredBaseRegUnits` from `X0-X28`, `Z0-Z31`, plus `FP/LR/SP`.
  - `QHiRegUnits` from `Q0_HI-Q31_HI`.
  - Per-instruction `SmallSet<Register, 8> SuperRegs`, then appends implicit-def operands carrying computed `isDead` and `isRenamable` bits.

Dependencies/integration role:
- Uses `AArch64InstrInfo`, `AArch64Subtarget`, `AArch64RegisterInfo`, `MachineRegisterInfo`, `TargetRegisterInfo`, and `MCTargetDesc/AArch64AddressingModes.h`.
- Integrates late in codegen, after register allocation/coalescing has erased `SUBREG_TO_REG`-style top-bit definition information but before final emission relies on complete physical-register def/use semantics.
- The pass is explicitly scoped as a temporary AArch64-only workaround for SRLT, rather than a generic coalescer redesign.

Risks:
- Correctness depends on assumptions stated in the header comment: whole-vreg spilling, no partial rematerialization overwriting high bits, and tied-operand merging semantics. If other passes violate those assumptions, the MIR may still be unsound before this repair pass runs.
- `PATCHPOINT` is skipped because defs may be non-register; other unusual opcodes with atypical def modeling could be fragile if they surface later.
- The super-reg selection logic is register-unit based and intentionally conservative; future register file extensions could require updating the allowed base sets or `Q*_HI` handling.

Study notes:
- The long comment is essential context: it explains why this is post-regalloc, why implicit-defs of virtual regs were avoided, and what alternatives were rejected.
- The core algorithm is small: discover widest safe super-reg for each physical def, then append implicit defs with propagated dead/renamable flags.
- The SVE nuance matters: scalar/FPR supers may become `Z` regs only when SVE or streaming SVE is available; otherwise the pass stops at `Q`-class width.
