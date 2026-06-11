# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/CaymanInstructions.td

Source group: `group-006446-b4db90263300`
Grouped report: `Docs/researches/groups/group-006446-b4db90263300_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/CaymanInstructions.td`
- Purpose: Cayman-only (`isCayman`) instruction definitions for the older R600-family backend, including arithmetic, RAT memory ops, VTX fetches, and selection patterns.
- `isCayman : Predicate<"Subtarget->hasCaymanISA()">` gates the entire file; nothing here is shared with newer GCN/GFX buffer instruction logic.
- Arithmetic coverage includes Cayman-specific forms like `MULADD_INT24_cm`, `MUL_INT24_cm`, reciprocal/log/exp/trig ops, `DIV_cm`, and emulated `AMDGPUurecip` lowering through `RECIP_IEEE_cm` plus a scaling multiply constant.
- `CF_END_CM` defines a Cayman clause terminator with explicit zeroed control fields.
- `RAT_STORE_DWORD*` and `RAT_STORE_TYPED_cm` define global-memory/RAT store operations; the notable quirk is `eop = 0` because Cayman does not use that bit.
- `VTX_READ_cm` is the shared fetch template for parameter/constant/global memory reads. It hardcodes many fetch control bits and writes `Word0` into `Inst{31-0}`.
- Concrete fetch ops (`VTX_READ_8_cm`, `_16_`, `_32_`, `_64_`, `_128_`) differ mainly in destination register class, channel masks, and `DATA_FORMAT`. `VTX_READ_32_cm` adds a register constraint tying source pointer and destination to avoid observed hangs; `VTX_READ_128_cm` documents a similar hazard without enforcing it.
- Integration role: the many `R600Pat` definitions connect address-space-specific DAG nodes (`vtx_id1_*`, `vtx_id2_*`, `vtx_id3_*`) to Cayman fetch instructions, so SelectionDAG lowering for R600/Cayman depends on these exact mappings.
- Risks:
  - this is legacy hardware-specific code with documented hardware hazard workarounds,
  - instruction semantics are partly encoded via magic numeric formats/opcodes,
  - missing or incorrect constraints can cause GPU hangs rather than clean compiler failures.
- Study note: read `VTX_READ_cm` and the three address-space pattern blocks together; they show the R600 backend’s older fetch-oriented memory model clearly.
