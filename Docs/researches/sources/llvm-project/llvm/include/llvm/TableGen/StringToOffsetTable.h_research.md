# Research: sources/llvm-project/llvm/include/llvm/TableGen/StringToOffsetTable.h

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/StringToOffsetTable.h`
- Purpose: interns strings into one concatenated blob and tracks per-string offsets for compact generated tables.
- Important symbols:
  - `StringOffset` maps unique strings to offsets.
  - `AggregateString` stores the combined string data.
  - Constructor options:
    - `AppendZero`: append NUL terminators between strings.
    - `ClassPrefix`: qualify emitted symbol names for static class members.
    - `UsePrefixForStorageMember`: control whether storage symbol emission uses the prefix.
  - APIs: `GetOrAddStringOffset`, `GetStringOffset`, `EmitStringTableDef`, `EmitString`.
- Dependencies/configuration: uses `StringMap`, `SmallString`, `StringExtras`, `std::optional`; emission relies on `raw_ostream`/`Twine` even though only declaration is shown.
- Integration role: common TableGen backend utility for compact string storage in generated C++ tables, reducing duplication and enabling offset-based references.
- Risks:
  - Offsets are layout-sensitive; changing `AppendZero` or emission strategy changes ABI of generated tables.
  - Empty string is forced to offset 0, which consumers may implicitly depend on.
  - MSVC-specific large-table fallback is documented; consumers should not assume emitted storage is always string-literal form.
- Study notes: important distinction between dedup/interning time and emission time. The table is optimized for generated static data, not dynamic lookup performance.
