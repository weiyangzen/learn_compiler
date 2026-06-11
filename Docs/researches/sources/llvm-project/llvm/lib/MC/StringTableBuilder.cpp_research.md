# Research: sources/llvm-project/llvm/lib/MC/StringTableBuilder.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/StringTableBuilder.cpp`
Provides a reusable string-table construction utility for multiple object formats. Its core job is to collect strings, assign stable offsets under per-format prefix/alignment rules, optionally suffix-deduplicate entries, and serialize the final table.

Important implementation details: `initSize` sets format-specific initial bytes (`0`, `1`, `2`, or `4`), `finalizeStringTable` optionally sorts strings with a reverse-tail multikey radix sort to maximize suffix sharing, and `write(uint8_t *Buf)` backfills leading size words for WinCOFF little-endian and XCOFF big-endian tables. `add` asserts WinCOFF callers only add long names and tracks optional per-string priority to bias packing order.

Integration role is cross-format infrastructure used by COFF/Mach-O/XCOFF and likely others. Risks/study notes: `clear()` resets maps but does not call `initSize()`, so callers rely on subsequent `add`/`finalize` semantics rather than constructor-time state alone; `finalize()` is disallowed for `DWARF`; and the suffix-sharing optimization means offsets are not insertion-order-stable unless `finalizeInOrder()` is used.
