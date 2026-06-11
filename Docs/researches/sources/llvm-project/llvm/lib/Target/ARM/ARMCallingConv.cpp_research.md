# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.cpp

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.cpp`
- Purpose: custom calling-convention routines that supplement TableGen-generated ARM CC lowering.
- Important symbols: `f64AssignAPCS`, `f64AssignAAPCS`, and `f64RetAssign` implement paired-register and mixed reg/stack handling for `f64`/`v2f64`; `CC_ARM_AAPCS_Custom_Aggregate` handles AAPCS VFP HFA/HVA contiguous-register allocation; `CC_ARM_AAPCS_Custom_f16`, `CC_ARM_AAPCS_VFP_Custom_f16`, and `CC_ARM_AAPCS_Common_Custom_f16_Stack` implement ARM-specific `f16`/`bf16` rules. The file ends by including `ARMGenCallingConv.inc`.
- Dependencies/config: uses `CCState`, `CCValAssign`, ARM register lists (`R`, `S`, `D`, `Q`), `MachineFunction` data layout/stack alignment, and `ARMSubtarget` context via `CCState`.
- Integration role: invoked by SelectionDAG/GlobalISel calling-convention assignment flows when the TableGen rules delegate to named custom handlers. It fills the gaps where allocation needs multi-step stateful logic.
- Risks/study notes: aggregate handling depends on `PendingLocs` state and `InConsecutiveRegs` flags across members, so ordering is critical. Several paths intentionally “waste” otherwise remaining argument registers to preserve ABI alignment guarantees. Big-endian stack-slot handling for `f16`/`bf16` is explicitly encoded by forcing 32-bit stack slots.
