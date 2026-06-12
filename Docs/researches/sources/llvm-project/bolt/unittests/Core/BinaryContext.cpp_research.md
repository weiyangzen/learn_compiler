# Research: sources/llvm-project/bolt/unittests/Core/BinaryContext.cpp

## Purpose
This gtest file validates selected `BinaryContext` and `BinarySection` behavior, especially AArch64 pending relocation encoding and base-address mapping calculations.

## Important APIs/data structures
The fixture `BinaryContextTester` initializes target support, constructs an in-memory ELF header, creates an `ObjectFile`, and creates a `BinaryContext`. Tests use `SegmentInfo`, `BinarySection`, `Relocation`, `MCSymbol`, `flushPendingRelocations`, and `getBaseAddressForMapping`.

## Control flow
Each parameterized test initializes a context for X86 or AArch64 depending on enabled targets. AArch64 relocation tests register `.text`, add pending relocations, flush them through a symbol-address callback, and compare encoded bytes. Base-address tests populate `SegmentMapInfo` and query mappings.

## Dependencies
It depends on LLVM target initialization, `ObjectFile`, DWARF context creation, BOLT core relocation and binary context classes, and gtest.

## Integration points
The tests cover low-level behavior used by BOLT rewriting, relocation emission, and perf memory-map matching.

## Risks
The in-memory ELF header is minimal and only suited to tested APIs. Optional relocation behavior depends on global `opts::ForcePatch` and `opts::Verbosity`, which can leak if other tests assume defaults.

## Test/build signals
Passing tests confirm exact AArch64 encodings for CALL26/JUMP26 and expected optional relocation skip diagnostics, plus expected base-address optional results.
