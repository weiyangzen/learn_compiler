# Research: sources/llvm-project/llvm/include/llvm/Config/AsmParsers.def.in

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/AsmParsers.def.in`
Purpose: CMake-generated template listing which LLVM targets in a given build provide assembly parsers. Important symbols/configuration: requires client macro `LLVM_ASM_PARSER(TargetName)`, expands `@LLVM_ENUM_ASM_PARSERS@`, then undefines the macro. Dependencies are build-system substitution at configure time. Integration role: compile-time enumeration mechanism used by target-registration code without hardcoding enabled targets. Risks/study notes: this file is intentionally template-only; behavior depends entirely on generated output for a particular build configuration.
