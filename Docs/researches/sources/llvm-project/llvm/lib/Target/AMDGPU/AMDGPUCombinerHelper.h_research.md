# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.h`
Purpose: Declares the AMDGPU-specific extension of `CombinerHelper`.  
Key symbols/config: constructor carrying `GCNSubtarget` and cached `SIInstrInfo`; public APIs mirror the helper implementations for foldable fneg, promoted f16 med3 expansion, `fmul+select -> fldexp`, and 32-bit mask matching.  
Dependencies/integration: thin interface layer between generated/handwritten combine rules and the implementation file.  
Risks/study notes: small header, but it defines the contract that TableGen-generated combiner code relies on, so signature changes ripple into generated combiner builds.
