# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTUtils.h

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTUtils.h`
- Purpose: declares the MC-layer kernel-code container `AMDGPUMCKernelCodeT`, which mirrors AMD kernel-code ABI fields while allowing selected members to be represented as `MCExpr*`.
- Important symbols: scalar ABI fields such as `amd_kernel_code_version_*`, `compute_pgm_resource_registers`, `code_properties`, alignment fields, `runtime_loader_kernel_symbol`, and `control_directives`; symbolic overlays `compute_pgm_resource1_registers`, `compute_pgm_resource2_registers`, `is_dynamic_callstack`, `wavefront_sgpr_count`, `workitem_vgpr_count`, `workitem_private_segment_byte_size`.
- API surface: `initDefault`, `validate`, `getMCExprForIndex`, `ParseKernelCodeT`, and two `EmitKernelCodeT` overloads for text and binary emission.
- Integration role: this struct is the data model shared between assembler parsing, textual emission, validation, and streamer serialization.
- Dependencies: `AMDKernelCodeT.h`, LLVM MC forward declarations, `ArrayRef`, `StringRef`; text emission uses `PrintHelper` with `MCAsmInfo`.
- Risks/study notes: only a subset of fields are symbolic, so callers must know which fields can survive as expressions; the file comments explicitly note naming must stay aligned with table-driven generation in `AMDKernelCodeTInfo.h`.
