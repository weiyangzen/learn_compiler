# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNVOPDUtils.cpp`
- Purpose: implements VOPD pairing analysis and a machine-scheduler DAG mutation that tries to place pairable VALU instructions adjacently for later dual-issue encoding.
- Important symbols/config:
  - `checkVOPDRegConstraints()` enforces scalar bus, literal, modifier, DPP/VOP3, VGPR overlap, and special VOPD3 restrictions.
  - `tryMatchVOPDPairVariant()` and `tryMatchVOPDPair()` decide X/Y assignment and whether plain VOPD or `VOPD3` encoding is legal.
  - `shouldScheduleVOPDAdjacent()` adapts matching logic into a `MacroFusionPredTy`.
  - `VOPDPairingMutation::apply()` greedily fuses candidate `SUnit`s when the subtarget supports VOPD and wave32.
- Dependencies: `SIInstrInfo`, `GCNSubtarget`, `AMDGPU::VOPD` metadata helpers, `ScheduleDAGInstrs`, `MacroFusion`, register info/MRI.
- Integration role: hooks into machine scheduling to improve chances that later lowering/encoding can emit packed VOPD instructions.
- Risks:
  - Greedy `O(n^2)` pairing may miss globally better pairings.
  - Correctness depends on detailed operand-class and anti-dependency logic; under-modeling here could produce illegal pairs, over-modeling could miss performance wins.
  - VOPD3 support is gated by multiple modifier and literal constraints, so ISA evolution can easily invalidate assumptions.
- Study notes: follow the flow `tryMatchVOPDPair()` -> `checkVOPDRegConstraints()` -> scheduler mutation; the helper comments document architecture-specific exceptions well.
