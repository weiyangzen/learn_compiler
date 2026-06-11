# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGISel.td

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGISel.td`
Purpose: Large TableGen source wiring AMDGPU GlobalISel operand matchers, node equivalences, custom renderers, and instruction-selection helper patterns.  
Key symbols/config: many `GIComplexOperandMatcher` defs (`gi_vsrc0`, `gi_vop3mods*`, `gi_smrd_*`, offsets/scratch/WMMA selectors), `GINodeEquiv` mappings from generic ops/intrinsics to AMDGPU pseudo/real nodes, helper pattern classes (`GISelSop2Pat`, `GISelVop2Pat`, etc.), and custom operand renderers like `gi_frameindex_to_targetframeindex`, `gi_extract_cpol`, `gi_fp_pow2_to_exponent`.  
Dependencies/integration: includes `AMDGPU.td` and `AMDGPUCombine.td`; this is core GlobalISel selection glue between generic MIR and AMDGPU-specific instructions/patterns.  
Risks/study notes: it encodes many selection-time ABI/legalization distinctions that SelectionDAG handled differently; comments around glue-less loads/stores and intrinsic equivalences are useful guides for why seemingly duplicate nodes exist.
