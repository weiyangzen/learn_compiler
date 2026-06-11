# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIARawSymbol.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIARawSymbol.cpp`
Purpose: the main DIA-backed raw-symbol adapter, plus symbol dumping and many typed property accessors. Important symbols: `VariantFromVARIANT`, `PrivateGetDIAValue` overloads, dump macros, child-search methods (`findChildren*`, `findInlineFrames*`, `findInlineeLines*`), and the large accessor surface mapping `IDiaSymbol` to LLVM enums/types. Dependencies/integration: depends on DIA COM, CodeView GUID/symbol formatting, UTF conversion, `PDBSymbol::create`, line/symbol enumerators, and higher-level typed symbol wrappers. Risks/study notes: extremely broad API surface means drift with DIA SDK changes is easy; `VariantFromVARIANT` allocates C strings manually for `VT_BSTR`, so ownership conventions matter; this file is the best study target for understanding what LLVM exposes from DIA and which fields are normalized into PDB enums.
