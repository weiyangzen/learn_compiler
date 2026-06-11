# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.h`
- Purpose: declares `AMDGPUMCInstLower` and a local helper for lowering certain constant `addrspacecast` null pointers.
- Key symbols/deps/integration: methods `lowerOperand`, `lower`, `lowerT16D16Helper`, `lowerT16FmaMixFP16`; inline `lowerAddrSpaceCast` converts private/local null-pointer casts into target null constants for MC emission.
- Risks/study notes: header embeds an anonymous-namespace inline helper, so behavior is translation-unit local; the null-cast lowering is intentionally narrow and only covers constant addrspacecast nulls.
