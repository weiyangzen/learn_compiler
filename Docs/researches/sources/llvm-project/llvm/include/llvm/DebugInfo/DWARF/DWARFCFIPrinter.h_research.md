# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFCFIPrinter.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFCFIPrinter.h`
Purpose: declares a utility for pretty-printing decoded DWARF CFI programs. The only exported symbol is `dwarf::printCFIProgram(const CFIProgram&, raw_ostream&, const DIDumpOptions&, unsigned IndentLevel, std::optional<uint64_t> Address)`; dependencies are low-level CFI program types and `DIDumpOptions`. Integration role is output-side only, used after separate CFI decoding/parsing; there are no policy knobs here beyond dump options and indentation.
