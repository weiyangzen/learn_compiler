# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFixCortexA57AES1742098Pass.cpp

Source group: `group-006475-21a4eff0399c`
Grouped report: `Docs/researches/groups/group-006475-21a4eff0399c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFixCortexA57AES1742098Pass.cpp`
Purpose: post-isel ARM `MachineFunctionPass` that inserts a defensive `VORRq qN, qN, qN` before AES instructions to work around Cortex-A57 erratum 1742098 / Cortex-A72 erratum 1655431 when an AES input register may have been last written by a narrow partial update.

Important symbols/configuration:
- `ARMFixCortexA57AES1742098 : MachineFunctionPass`: requires `NoVRegs`, preserves CFG, depends on `ReachingDefInfoWrapperPass`.
- `AESFixupLocation`: records insertion block, insertion point, and the AES operand needing sanitization.
- `isFirstAESPairInstr`: only `ARM::AESD` and `ARM::AESE` trigger analysis.
- `isSafeAESInput`: whitelist-based classifier for instructions known to fully define the relevant vector register; accepts many AES, bitwise, VMOV, and VLD forms, often only when predicated `AL`.
- `analyzeMF`: uses `ReachingDefInfo::getGlobalReachingDefs` plus live-in checks to decide whether to insert fixups adjacent to the AES use, at function entry, or immediately after a single unsafe defining instruction.
- `insertAESFixup`: emits `ARM::VORRq` with def and two killed uses of the same register, preserving renamable state.

Dependencies:
- ARM backend opcode/register info via `ARMBaseInstrInfo`, `ARMBaseRegisterInfo`, `ARMSubtarget`.
- Generic machine pass infrastructure and `ReachingDefAnalysis`.
- Relies on subtarget predicates `hasAES()` and `fixCortexA57AES1742098()` to activate.

Integration role:
- Runs only when the target both supports AES and requests the erratum workaround feature.
- Operates after virtual registers are gone, making physical-register reaching-def reasoning explicit.
- Repairs microarchitectural safety without changing logical values, by forcing a full-width vector rewrite before the vulnerable AES op.

Risks:
- The safety classifier is conservative and whitelist-based; missed safe forms cause extra fixups, while missed unsafe forms would be correctness bugs for affected CPUs.
- Live-in and multi-def paths are intentionally over-conservative, so loops or merge-heavy CFGs may get more fixups than strictly necessary.
- There is no deduplication of equivalent fixups if multiple operands/paths choose the same insertion site.
- The pass asserts a specific AES operand format (`3` explicit operands, `1` explicit def); backend opcode format changes would require updates.

Study notes:
- The core reasoning is “ensure at least one known full-width write exists between any potentially partial write and `AESE/AESD`.”
- `analyzeMF` is the key function: it separates three cases cleanly: live-in, single unsafe reaching def, and multiple/unknown unsafe reaching defs.
- The inserted `VORRq` is chosen because it rewrites all 128 bits while being value-preserving, which is exactly the microarchitectural workaround needed.
