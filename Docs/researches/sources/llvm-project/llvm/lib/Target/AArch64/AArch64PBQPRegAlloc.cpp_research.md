# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.cpp

Source group: `group-006406-04af4f69a18f`
Grouped report: `Docs/researches/groups/group-006406-04af4f69a18f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.cpp`

Purpose: implements AArch64-specific PBQP register-allocation constraints for Cortex-A57 FP/ASIMD multiply-accumulate patterns. The file biases allocator choices toward a balanced odd/even FP register mix by encoding parity preferences into PBQP edge costs, effectively mirroring the load-balancing policy described in the header comment.

Important symbols and behavior:
- `isOdd(unsigned reg)`: hardcoded parity classifier for `S`, `D`, and `Q` FP/NEON registers. Any unexpected register reaches `llvm_unreachable`, so callers must already have filtered to the expected classes.
- `haveSameParity(unsigned reg1, unsigned reg2)`: asserts both registers are FP/NEON via `AArch64InstrInfo::isFpOrNEON` and compares `isOdd`.
- `A57ChainingConstraint::addIntraChainConstraint(...)`: adds or refines a PBQP edge between accumulator-like values `Rd` and `Ra`. New edges assign `infinity` for overlapping physical-register interference and otherwise score `0.0` for same parity, `1.0` for opposite parity. Existing edges are strengthened so opposite-parity choices remain strictly more expensive than any same-parity choice.
- `A57ChainingConstraint::addInterChainConstraint(...)`: tracks active accumulator chains in `Chains`, migrates chain identity from `Ra` to `Rd`, then refines edges between overlapping live chains so same-parity assignments across distinct chains become more expensive than opposite-parity ones.
- `regJustKilledBefore(...)`: uses `LiveIntervals` and instruction `SlotIndex` to retire expired chain members.
- `A57ChainingConstraint::apply(...)`: scans each `MachineBasicBlock`, clears chain state per block, expires dead chains before each instruction, and only reacts to specific AArch64 fused multiply-add/sub opcodes plus `FMLAv2f32` / `FMLSv2f32`.

Dependencies:
- PBQP graph APIs from `llvm/CodeGen/RegAllocPBQP.h` and `PBQPRAConstraint`.
- liveness/interference queries from `LiveIntervals`.
- target-specific register facts from `AArch64InstrInfo`, `AArch64RegisterInfo`, and `TargetRegisterInfo::regsOverlap`.
- machine IR traversal via `MachineFunction`, `MachineBasicBlock`, and `MachineInstr`.

Integration role: this is the concrete backend policy implementation behind the AArch64 PBQP constraint hook declared in the companion header. It does not allocate registers itself; it mutates PBQP costs so the generic PBQP allocator prefers parity patterns believed to schedule better on Cortex-A57.

Risks:
- Parity knowledge is fully enumerated and duplicated by register name; adding/removing relevant FP register classes would require manual updates.
- `llvm_unreachable` and FP/NEON assertions make this brittle if the constraint is ever applied to unexpected registers.
- `Chains.clear()` at basic-block boundaries intentionally limits scope; the inline `FIXME` shows uncertainty about whether MF-wide tracking would be more correct.
- In the chain-expiration loop, `toDel` is recreated inside the `for (auto r : Chains)` iteration, which works but is awkward and worth scrutiny if the logic changes.
- Cost refinement assumes the PBQP edge already exists in inter-chain handling and asserts otherwise.

Study notes:
- Read this as a cost-shaping pass over PBQP edges, not as a standalone optimizer.
- The key policy is asymmetric by context: inside one chain it prefers same parity; across simultaneously live chains it prefers opposite parity.
- The opcode switch is the practical definition of which instruction forms participate in this model.
