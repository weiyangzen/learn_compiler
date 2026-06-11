# Research: sources/llvm-project/llvm/lib/Support/DJB.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DJB.cpp`
- Purpose: case-folding DJB hash for strings, with Unicode-aware fallback matching DWARF v5 folding requirements.
- Important symbols/config: `caseFoldingDjbHash`, `fastCaseFoldingDjbHash`, `foldCharDwarf`, helper `chopOneUTF32`, `toUTF8`.
- Dependencies: `ConvertUTF`, `Unicode.h`, `DJB.h`.
- Integration role: hashing layer for case-insensitive symbol/name handling where ASCII fast path is common but Unicode folding must remain correct.
- Risks: non-ASCII decoding uses lenient UTF-8 conversion, so malformed input still produces a “reasonable” codepoint stream instead of hard failure; folding is simple case folding plus DWARF-specific special-case for dotted/dotless I, not full locale-aware folding.
- Study notes: ASCII input stays entirely in the fast path; non-ASCII path round-trips each folded codepoint back to UTF-8 before feeding `djbHash`.
