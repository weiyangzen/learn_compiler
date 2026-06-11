# Research: sources/llvm-project/llvm/include/llvm/Config/AsmPrinters.def.in

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/AsmPrinters.def.in`
Purpose: analogous build-generated template enumerating enabled assembly printers. Important symbols/configuration: requires `LLVM_ASM_PRINTER(TargetName)`, substitutes `@LLVM_ENUM_ASM_PRINTERS@`, and undefines the macro afterward. Dependencies are CMake/configure-time generation. Integration role: target-registration and feature-enumeration glue for asm printer support. Risks/study notes: same pattern as parser/disassembler defs; consumers must define the macro before inclusion.
