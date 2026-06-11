# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewRegisters.def

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewRegisters.def`
Purpose: X-macro list of CodeView register IDs across supported architectures.

Key symbols/config: requires one or more register-set selection macros (`CV_REGISTERS_ALL`, `..._X86`, `..._ARM`, `..._ARM64`, `..._MIPS`); enumerates shared, x86/x64, ARM, ARM64, and MIPS registers, with macro push/pop around conflicting host macros. Dependencies/integration: included by `CodeView.h` to build `RegisterId`. Risks/study notes: names intentionally preserve official ambiguities like `AMD64_YMM0`; consumers should not assume one contiguous namespace per architecture.
