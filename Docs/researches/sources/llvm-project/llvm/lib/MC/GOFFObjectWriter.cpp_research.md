# Research: sources/llvm-project/llvm/lib/MC/GOFFObjectWriter.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/GOFFObjectWriter.cpp`
Purpose: emits GOFF object files for z/OS-style targets, including record-framed output, symbol definition records, text records, relocation directory records, and end records.

Important symbols/configuration:
- `GOFFOstream` abstracts fixed-size physical records and logical-record continuation flags; it buffers one physical record at a time.
- `GOFFSymbol` is a write-only carrier for ESD record fields across SD/ED/LD/PR/ER symbol kinds.
- `GOFFWriter` drives emission: header, symbol definitions, text records, relocations, end record.
- `TextStream` adapts `raw_ostream` to chunk section contents into GOFF TXT logical records.
- `recordRelocation` in `GOFFObjectWriter` computes fixed immediate values or stores `GOFFRelocationEntry` records for later compressed RLD emission.

Dependencies:
- Uses GOFF binary definitions, GOFF MC section/symbol/attribute classes, endian helpers, and EBCDIC conversion.

Integration role:
- Target-independent MC object writer implementation for GOFF; selected by `MCAsmBackend` for `Triple::GOFF`.

Risks:
- GOFF record framing and continuation flags are manual; incorrect buffering corrupts the file format.
- Symbol names are converted to EBCDIC and length-limited; oversized names are fatal.
- Some relocation classes have strict section/definition rules and report errors instead of recovering.

Study notes:
- The file has two distinct layers: physical record writing (`GOFFOstream`) and semantic object construction (`GOFFWriter`).
- Relocations are compressed by reusing previous IDs/offsets inside RLD items, so sort order matters.
