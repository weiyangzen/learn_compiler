# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/GOFF.h

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/GOFF.h`
Purpose: common GOFF format constants and helpers for IBM z/OS object records.

Important symbols/configuration: record size constants, `RecordType`, many ESD/RLD/END enums, `Flags` bitfield helper with System/390 bit numbering, and higher-level wrappers `SymbolFlags` and `BehavioralAttributes` that generate typed setters/getters via macros.

Dependencies: `llvm/Support/DataTypes.h`.

Integration role: central definition layer for GOFF readers/writers; the typed flag helpers are the key abstraction beyond plain enums.

Risks: the bit numbering is nonstandard from a C++ perspective, so the `Flags::bits` helper is correctness-critical; comments mention a spec mismatch for `MaxDataLength`, so this header already encodes defensive divergence from published documentation.

Study notes: the `Flags` class is the main thing to understand first. Most higher-level GOFF metadata access is built on top of its reversed-bit-index convention.
