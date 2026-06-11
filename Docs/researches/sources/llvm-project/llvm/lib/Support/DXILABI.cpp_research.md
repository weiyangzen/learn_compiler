# Research: sources/llvm-project/llvm/lib/Support/DXILABI.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DXILABI.cpp`
- Purpose: stable ABI-facing string mapping for DXIL resource classes.
- Important symbols/config: `dxil::getResourceClassName`, enum `dxil::ResourceClass`.
- Dependencies: `DXILABI.h`, `ErrorHandling.h`.
- Integration role: tiny but ABI-sensitive helper for DXIL metadata/serialization code that must preserve exact naming.
- Risks: exhaustive switch ends in `llvm_unreachable`, so invalid enum values are programmer errors, not recoverable runtime cases.
- Study notes: notable mapping is `CBuffer -> "CBV"` rather than the enum spelling.
