# Research: sources/llvm-project/llvm/lib/TableGen/StringToOffsetTable.cpp

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/StringToOffsetTable.cpp`
This file builds and emits a deduplicated concatenated string table plus offsets into it.

- Purpose: intern strings into one aggregate buffer and emit C++ definitions for table-backed lookup.
- Important symbols/configuration:
  - `GetOrAddStringOffset()` inserts into `StringOffset` and appends to `AggregateString` only on first sighting.
  - `AppendZero` controls whether strings are null-terminated in the aggregate.
  - `EmitStringTableDef()` emits storage plus an `llvm::StringTable` wrapper.
  - `EmitLongStrLiterals` selects between one large string-literal form and a character-array fallback for MSVC long-literal issues.
  - `ClassPrefix` and `UsePrefixForStorageMember` affect symbol naming/storage linkage.
  - `EmitString()` emits the aggregate as escaped multi-line string literal chunks.
- Dependencies:
  - Uses LLVM formatting/output support and TableGen error handling.
  - `EmitStringTableDef()` depends on `llvm::StringTable` expectations from generated consumer code.
- Integration role:
  - Backend support utility for generated tables that need compact string storage and stable offsets.
  - Emits source-level storage definitions, so it sits on the ABI/codegen boundary.
- Risks:
  - `EmitStringTableDef()` hard-fails if `AppendZero` is false because `llvm::StringTable` requires null terminators.
  - The implementation assumes the aggregate starts with an empty string and ends with a terminator; assertions enforce that layout during emission.
  - Large-output behavior differs by `EmitLongStrLiterals`; build configuration must match compiler limits.
- Study notes:
  - Focus on the storage layout invariant: deduplicated strings, optional trailing `\0`, offset equals previous aggregate length.
  - `EmitStringTableDef()` is the more important path for generated structured tables; `EmitString()` is a raw literal emitter.
