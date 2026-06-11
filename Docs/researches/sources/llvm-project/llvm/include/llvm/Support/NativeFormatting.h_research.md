# Research: sources/llvm-project/llvm/include/llvm/Support/NativeFormatting.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/NativeFormatting.h`
- Purpose: declares low-level formatting helpers for integers, hex, and floating-point output to `raw_ostream`, likely underpinning LLVM’s stream formatting utilities.
- Key symbols: enums `FloatStyle`, `IntegerStyle`, `HexPrintStyle`; exported helpers `getDefaultPrecision`, `isPrefixedHexStyle`, overloaded `write_integer`, `write_hex`, `write_double`.
- Dependencies/integration/risk: depends on `raw_ostream` and `std::optional`; all APIs are declaration-only with `LLVM_ABI`, so ABI stability matters. Study note: width/precision are optional or minimum-digit based, so caller-side formatting semantics are explicit rather than stream-state driven.
