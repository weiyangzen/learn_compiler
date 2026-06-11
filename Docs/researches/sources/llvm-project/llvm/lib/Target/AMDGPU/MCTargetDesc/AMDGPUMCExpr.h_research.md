# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.h`
- Purpose: declares AMDGPU-specific `MCTargetExpr` subclass used to carry target-only MC expressions through asm parsing, folding, printing, and relocation emission.
- Important symbols: `AMDGPUMCExpr::VariantKind` covers metadata/resource computations (`AGVK_Or`, `AGVK_Max`, `AGVK_ExtraSGPRs`, `AGVK_TotalNumVGPRs`, `AGVK_AlignTo`, `AGVK_Occupancy`, `AGVK_InstPrefSize`, literal wrappers); `Specifier` models symbol relocation suffixes like `@gotpcrel`, `@rel64`, `@abs64`.
- Dependencies: LLVM MC layer types (`MCExpr`, `MCAssembler`, `MCValue`, `MCStreamer`, `MCFragment`, `MCContext`); helper namespace functions expose folding/printing/literal inspection to the rest of the AMDGPU backend.
- Integration role: this is the type boundary between generic MC expressions and AMDGPU metadata/resource expressions used later by kernel descriptor and streamer code.
- Risks/study notes: many behaviors are only declared here; the file signals that some expressions may not fully evaluate until assembler context is available, and that “target expr” classification is broad (`classof` accepts any `MCExpr::Target`), so callers must know they truly have an AMDGPU expression.
