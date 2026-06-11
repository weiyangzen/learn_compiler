# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTUtils.cpp

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTUtils.cpp`
- Purpose: implements parsing, validation, pretty-printing, and binary emission for `AMDGPUMCKernelCodeT`, bridging plain kernel-code fields and `MCExpr`-backed symbolic fields in the MC layer.
- Important symbols: `GEN_HAS_MEMBER` generates compile-time probes for table-driven field support; `get_amd_kernel_code_t_FldNames` / `FldAltNames`, `hasMCExprVersionTable`, `getMCExprIndexTable`, `getPrinterTable`, and `getParserTable` all derive per-field behavior from `Utils/AMDKernelCodeTInfo.h`.
- Parsing/printing flow: scalar fields use `expectAbsExpression`, `parseField`, and `parseBitField`; symbolic fields use `parseExpr`; composite register fields use `maskShiftSet` / `maskShiftGet` plus `SIDefines.h` bitfield macros.
- Integration role: this is the MC-side entry point used by assembler-style `.amd_kernel_code_t` handling, and the binary `EmitKernelCodeT(MCStreamer&)` serializes the final layout in ABI field order.
- Dependencies: `AMDKernelCodeT.h`, `AMDGPUBaseInfo`, `SIDefines.h`, `SIDefinesUtils.h`, `MCAsmParser`, `MCExpr`, `MCStreamer`, `MCSubtargetInfo`.
- Risks: the implementation is tightly coupled to `AMDKernelCodeTInfo.h` field order and names; `get_amd_kernel_code_t_FieldIndex` relies on `lookup(name) - 1`; `validate` only checks absolute `compute_pgm_resource1_registers`; bitfield parsing masks silently instead of range-checking.
- Study note: `initDefault` contains `AMDGPUMCKernelCodeT();` as a discarded temporary, so this function does not visibly reset `*this` before `initDefaultAMDKernelCodeT(*this, STI)`; that line is worth double-checking in context.
