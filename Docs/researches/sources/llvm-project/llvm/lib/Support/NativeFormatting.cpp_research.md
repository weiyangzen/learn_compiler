# Research: sources/llvm-project/llvm/lib/Support/NativeFormatting.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/NativeFormatting.cpp`
- Purpose: low-level integer, hex, and floating-point formatting helpers for `raw_ostream`.
- Important symbols: `write_integer` overloads, `write_hex`, `write_double`, `isPrefixedHexStyle`, `getDefaultPrecision`.
- Dependencies/integration: uses lightweight buffer formatting plus `llvm::format`; this is lower-level than iostream formatting and tuned for LLVM output paths.
- Risks/study notes: integer formatting optionally inserts commas or zero padding. Hex output width is capped. Floating-point formatting contains platform-specific fixes for Windows `%e` behavior and negative zero handling.
