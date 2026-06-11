# Research: sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLResource.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLResource.h`
- Purpose: lightweight HLSL resource aliases/constants shared across frontend code.
- Content: re-exports `dxil::ResourceClass` and `dxil::ResourceDimension` into `llvm::hlsl`, plus defines `CBufferRowSizeInBytes = 16`.
- Integration role: establishes a common frontend-facing vocabulary without forcing callers to spell DXIL namespace names directly.
- Study note: intentionally minimal; current comment says direct DXIL ABI enums are used “for now”, implying possible future abstraction changes.
