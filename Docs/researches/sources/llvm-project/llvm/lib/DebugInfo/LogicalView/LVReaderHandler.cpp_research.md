# Research: sources/llvm-project/llvm/lib/DebugInfo/LogicalView/LVReaderHandler.cpp

Source group: `group-006326-929edc26262f`
Grouped report: `Docs/researches/groups/group-006326-929edc26262f_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/LVReaderHandler.cpp`
- Purpose: top-level orchestration for input handling. It detects file/container format, constructs the appropriate reader (`LVDWARFReader` or `LVCodeViewReader`), handles archives/fat binaries/PDBs, and optionally prints or compares resulting logical views.
- Important symbols/configuration:
  - `process()` runs the full pipeline: `createReaders()`, `printReaders()`, `compareReaders()`.
  - `createReader(...)` dispatches on `ObjectFile`/`PDBFile` and object format: COFF -> `LVCodeViewReader`, ELF/MachO/Wasm -> `LVDWARFReader`.
  - `handleBuffer()` is the main format switch:
    - PDB: prefers matching `.exe`/`.dll` or `.o`/`.obj`/`.lib`, otherwise loads the PDB directly.
    - PE/COFF executable: resolves associated PDB and re-enters `handleFile`.
    - other binaries: goes through `createBinary()` then `handleObject(...)`.
  - `searchForExe()` validates an `.exe`/`.dll` candidate by checking that its discovered PDB path matches the requested PDB path.
  - `compareReaders()` compares readers pairwise if compare execution is enabled and at least two views exist.
- Dependencies:
  - LLVM object model: `ObjectFile`, `Archive`, `MachOUniversalBinary`, `createBinary`, `identify_magic`.
  - PDB APIs: `loadDataForPDB`, `loadDataForEXE`, `NativeSession::searchForPdb`.
  - LogicalView reader classes and `LVCompare`.
- Integration role: this is the front door from CLI/input list into LogicalView. It hides container and debug-format differences and builds a uniform reader list for later print/compare passes.
- Risks:
  - `handleObject(..., StringRef Buffer, ...)` derives `FileFormatName` from the first line of a raw buffer; the `if (Pos)` / `substr(0, Pos - 1)` logic is fragile for `Pos == 0` and may trim incorrectly.
  - Several fallback paths intentionally `consumeError` and keep searching, which is practical but can hide why a preferred match failed.
  - Pairwise compare ignores an odd trailing reader if the reader count is odd.
- Study notes:
  - The key split is “container/file detection” here vs “semantic debug parsing” in the concrete readers.
  - For CodeView/PDB flows, note the two-step association: PDB may need an executable/object for richer address and section context.
