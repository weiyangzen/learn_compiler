# Research: sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBankInfo.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBankInfo.cpp`
Purpose: constructs BPF register-bank info from generated TableGen support. Important symbol: `BPFRegisterBankInfo` just initializes `BPFGenRegisterBankInfo`. Integration role: supplies register-bank metadata to GlobalISel. Risk/study: real bank behavior is mostly hidden in generated code and the `.td` bank definitions.
