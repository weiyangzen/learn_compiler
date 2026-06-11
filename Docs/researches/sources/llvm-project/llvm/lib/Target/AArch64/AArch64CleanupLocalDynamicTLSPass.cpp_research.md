# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CleanupLocalDynamicTLSPass.cpp

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CleanupLocalDynamicTLSPass.cpp`
- **Purpose:** machine-function optimization that deduplicates repeated local-dynamic TLS module-base lookups inside dominance regions.
- **Key symbols/config:** pass `LDTLSCleanup`; `runOnMachineFunction`; recursive dominator walk `VisitNode`; helpers `replaceTLSBaseAddrCall` and `setRegister`.
- **Trigger conditions:** only runs when the function is not skipped and `AArch64FunctionInfo::getNumLocalDynamicTLSAccesses()` reports at least two accesses; it targets `AArch64::TLSDESC_CALLSEQ` whose symbol operand is exactly `"_TLS_MODULE_BASE_"`.
- **Dependencies/integration:** uses `MachineDominatorTree`, `MachineRegisterInfo`, `TargetOpcode::COPY`, and the convention that the TLS base address result is in `X0`. It runs after TLS lowering has materialized local-dynamic call sequences.
- **Risks:** matching is intentionally narrow and opcode/symbol-specific; correctness depends on SSA dominance and the assumption that later users can consume a copied `X0` result; erasing the original call must also erase additional call info when present.
- **Study notes:** simple pass with high leverage: first qualifying call is followed by a copy into a new vreg, later dominated calls are replaced by copies from that vreg back into `X0`.
