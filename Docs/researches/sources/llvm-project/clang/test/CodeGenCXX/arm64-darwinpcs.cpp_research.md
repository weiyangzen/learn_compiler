# Research: sources/llvm-project/clang/test/CodeGenCXX/arm64-darwinpcs.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-darwinpcs.cpp`
- Purpose: Compares default AArch64 ABI vs `-target-abi darwinpcs` for integer-extension and empty-struct passing.
- Key points: `test_extensions` checks `zeroext/signext` only under DarwinPCS; `test_empty(Empty)` takes no argument under DarwinPCS but takes a coerced `i64` otherwise. Study note: this file is a minimal ABI-difference probe rather than a full feature test.
