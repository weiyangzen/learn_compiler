# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPU.td

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPU.td`
Purpose: top-level TableGen description for the AMDGPU target, defining pointer value types, reusable subtarget-feature generators, hundreds of feature bits, generation/ISA feature sets, assembler predicates, hardware modes, and the `Target`/parser/writer objects. Important symbols/configuration: `AMDGPUSubtargetFeature`, `FeatureSet`, generation defs like `FeatureGFX9`/`FeatureISAVersion*`, predicates like `isGFX*` and `Has*`, asm parser variants, `WaveSizeVT`, and the included `.td` subfiles that supply schedules, processors, instructions, registers, calling conventions, and searchable tables. Integration/risk/study notes: this file is a declarative backbone for generated backend code; the main study focus is feature implication chains and predicate composition, because duplication between C++ subtarget logic and TableGen predicates is where drift risk usually appears.
