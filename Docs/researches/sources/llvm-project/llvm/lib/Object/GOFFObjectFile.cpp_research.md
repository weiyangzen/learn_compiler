# Research: sources/llvm-project/llvm/lib/Object/GOFFObjectFile.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/GOFFObjectFile.cpp`
- Purpose: implements LLVM’s reader for IBM z/OS GOFF objects, building section/symbol views from fixed-size GOFF records and continuation records.
- Important symbols/config: constructor validates record sizing and HDR/END framing, then indexes ESD/TXT records, constructs `SectionList`, and tracks continuation semantics; symbol/section queries use `ESDRecord`/`TXTRecord` helpers; content materialization happens in `getSectionContents`; record payload stitching is centralized in `Record::getContinuousData`.
- Dependencies/integration: depends on `llvm/BinaryFormat/GOFF.h`, `llvm/Object/GOFF.h`, EBCDIC conversion, and generic `ObjectFile` APIs; this is the GOFF backend mapping record-oriented GOFF storage into LLVM’s iterator-based object model.
- Risks/study notes: parsing is stateful across record boundaries and continuation bits, so malformed sequencing is a primary failure mode; names/content require multi-record reconstruction and EBCDIC-to-UTF8 conversion; section content is lazily expanded and cached, with fill-byte semantics meaning “zero-init” cannot be inferred from absence of bytes.
