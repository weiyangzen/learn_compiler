# Research: sources/llvm-project/llvm/lib/Support/ConvertEBCDIC.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/ConvertEBCDIC.cpp`
- Purpose: converts between UTF-8/ISO-8859-1-compatible input and EBCDIC code page IBM-1047.
- Important symbols/config: static translation tables `ISO88591ToIBM1047` and `IBM1047ToISO88591`, `ConverterEBCDIC::convertToEBCDIC`, `convertToUTF8`.
- Dependencies: only `StringRef`, `SmallVectorImpl<char>`, and standard `std::error_code`.
- Integration role: isolated charset bridge for platforms or tool flows that need EBCDIC interchange.
- Risks: `convertToEBCDIC` only accepts ASCII plus 2-byte UTF-8 sequences starting with `0xC2/0xC3`; longer UTF-8 sequences fail; output buffer must start empty by assertion.
- Study notes: conversion is table-driven and byte-oriented, not general Unicode normalization/transcoding.
