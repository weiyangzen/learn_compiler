# Research: sources/llvm-project/llvm/lib/Support/TarWriter.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/TarWriter.cpp`
- Minimal tar archive writer with USTAR headers and PAX fallback for long paths; not a general metadata-preserving tar implementation.
- Important pieces are `UstarHeader`, `formatPax`, `computeChecksum`, `splitUstar`, `writePaxHeader`, `writeUstarHeader`, and `TarWriter::append`; files are block-aligned to 512 bytes and deduplicated by full archive path.
- Risks/study notes: metadata is sparse and partly fixed (`Mode` hardcoded, no rich ownership/time fields); `splitUstar` deliberately caps prefix length at 137 bytes for old GNU tar compatibility, so more paths fall back to PAX.
