# Research: sources/llvm-project/clang/test/CIR/CodeGen/constant-inits.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/constant-inits.cpp`
- Purpose: regression suite for constant global initialization of records, arrays, packed/aligned structs, and several bitfield layouts.
- Important symbols/config: checks `#cir.const_record`, `#cir.const_array`, `#cir.zero`, anonymous record layouts for packed bitfield storage, and exact byte-level encodings.
- Dependencies: relies on record layout decisions, `[[no_unique_address]]`, `[[gnu::packed]]`, `alignas`, and C++ constant initialization.
- Integration role: acts as a structural contract for CIR constant emitter output and highlights differences versus OGCG padding/undef treatment.
- Risks: layout-sensitive and target-sensitive; OGCG intentionally leaves some padding `undef` where CIR/LLVM zero-fill, so tests encode behavioral mismatch rather than convergence.
- Study notes: the bitfield globals are the most informative part because they show how CIR serializes packed sub-byte values into raw bytes.
