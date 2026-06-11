# Research: sources/llvm-project/llvm/include/llvm/Support/RISCVAttributeParser.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/RISCVAttributeParser.h`
- Purpose: declares a RISC-V ELF compact-attribute parser specialization.
- Key symbols: `RISCVAttributeParser` deriving from `ELFCompactAttrParser`, `DisplayHandler`, static `displayRoutines[]`, override `handler`, and per-tag helpers `unalignedAccess`, `stackAlign`, `atomicAbi`.
- Dependencies/integration/risk: depends on `ELFAttrParserCompact.h` and `RISCVAttributes.h`; constructors bind the parser to `"riscv"` and the RISC-V tag map. Study note: tag dispatch is table-driven through `DisplayHandler`, so parser behavior is tightly coupled to enum coverage in `RISCVAttributes.h`.
