# Research: sources/llvm-project/llvm/lib/CodeGen/MachineBlockHashInfo.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineBlockHashInfo.cpp`
- Purpose: computes stable-ish per-MBB hashes for downstream consumers such as basic-block section profile data. The result blends block offset, opcode-only hash, full-instruction hash, and neighbor hash, then folds each component to 16 bits.
- Important symbols: `hash_16_bytes` is explicitly frozen as on-disk-format logic; `hashBlock` skips meta instructions and terminators, optionally hashing operands via `stableHashValue`; `fold_64_to_16` and the `static_assert`s enforce hash stability. `MachineBlockHashInfoResult` stores final hashes keyed by `MachineBasicBlock*`.
- Dependencies/integration: depends on `MachineStableHash`, `MachineFunction`, CFG predecessor/successor relations, and pass-manager plumbing for legacy/new PM plus a printer pass.
- Risks/study notes: the comments explicitly treat exact hash output as serialized-format ABI, so even “better” hash changes require format versioning. Neighbor hash depends on traversal order of successors and predecessors as exposed by CFG containers, so determinism relies on those orders being stable for equivalent MIR.
