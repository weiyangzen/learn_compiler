# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArch.td

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArch.td`
TableGen root for the entire target. It defines subtarget features and predicates (LA32/LA64 split, `Feature32S`, FP/LSX/LASX/LVZ/LBT, `FeatureRelax`, `LaGlobalWithAbs/Pcrel`, `FeatureLAMCAS`, `FeatureSCQ`, tuning flags), processor models (`generic-la32`, `loongarch64`, `la664`, etc.), parser/writer configuration, and pulls in register/calling-convention/instruction descriptions. Integration-wise this drives most generated backend files referenced elsewhere; the main risk is semantic spread, because relocation policy, parser predicates, and processor defaults all originate here and must stay aligned with handwritten code.
