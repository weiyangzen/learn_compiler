# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.h

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.h`
- Purpose: declares the public VOPD pairing utilities used by schedulers or later AMDGPU backend stages.
- Important symbols/config:
  - `checkVOPDRegConstraints(...)`
  - `VOPDMatchInfo { MIX, MIY, IsVOPD3 }`
  - `tryMatchVOPDPair(...)`
  - `createVOPDPairingMutation()`
- Dependencies: `MachineScheduler.h`, forward declarations for `MachineInstr` and `SIInstrInfo`, and C++ `std::optional`.
- Integration role: small API surface bridging instruction legality checks and scheduler mutation creation.
- Risks: the API exposes raw `MachineInstr*` in `VOPDMatchInfo`; callers must preserve instruction lifetime/order assumptions.
- Study notes: this header is intentionally minimal; the real behavior is entirely in the `.cpp`.
