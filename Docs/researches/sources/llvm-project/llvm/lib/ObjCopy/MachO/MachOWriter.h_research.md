# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.h`
- Purpose: declares the Mach-O writer and its staged emission helpers.
- Important symbols: constructor captures `Object`, output traits (`Is64Bit`, `IsLittleEndian`, `PageSize`, `OutputFileName`), `MachOLayoutBuilder`, and the `write()/finalize()/totalSize()` API.
- Dependencies/integration: sits between transformed Mach-O objects and output streams; layout builder is embedded, so layout and write are intentionally coupled.
- Risks/study notes: `strTableSize()` is declared but not defined in the visible implementation, implying dead declaration or omitted source elsewhere.
