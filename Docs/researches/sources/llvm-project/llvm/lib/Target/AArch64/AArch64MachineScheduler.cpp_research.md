# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.cpp`
- Purpose: customizes post-RA scheduling tie-breaking so certain AArch64 stores are emitted in ascending address order when safe.
- Important symbols/config: `needReorderStoreMI` recognizes `STRQ/STURQ/STPQ` cases, gated by subtarget `isStoreAddressAscend()` for single Q stores and requiring immediate offsets. `mayOverlapWrite` computes byte offsets and detects overlap for stores with the same base.
- Dependencies: depends on `AArch64InstrInfo` memory helpers and `AArch64Subtarget`; plugs into generic scheduler infrastructure via `AArch64PostRASchedStrategy::tryCandidate`.
- Integration role: a small target-specific refinement on top of `PostGenericScheduler`, affecting only candidate choice, not dependence construction.
- Risks: it only handles a narrow opcode subset and assumes offset-operands are immediate. Overlap logic is conservative when bases differ and special-cases paired stores via doubled scale.
- Study notes: this file is intentionally tiny; read it together with the header and the generic `PostGenericScheduler` contract.
