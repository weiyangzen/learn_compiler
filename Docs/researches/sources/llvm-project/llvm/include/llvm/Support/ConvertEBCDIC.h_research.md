# Research: sources/llvm-project/llvm/include/llvm/Support/ConvertEBCDIC.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ConvertEBCDIC.h`
- Purpose: declarations for conversion between UTF-8 and EBCDIC-1047.
- Important symbols: `ConverterEBCDIC::convertToEBCDIC` returning `std::error_code`, and `convertToUTF8` returning `void`.
- Dependencies: `SmallVector`, `StringRef`, `Compiler.h`, `<system_error>`.
- Integration role: specialized charset bridge likely needed for z/OS or EBCDIC-hosted tooling paths.
- Risks/study notes: asymmetrical error API is notable: UTF-8->EBCDIC reports errors, EBCDIC->UTF8 does not in this declaration set; correctness details and invalid-sequence policy are entirely in the unseen implementation.
