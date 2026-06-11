# Research: sources/llvm-project/llvm/lib/Support/ConvertUTF.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/ConvertUTF.cpp`
- Purpose: low-level Unicode transcoding implementation between UTF-8, UTF-16, and UTF-32, derived from Unicode reference code.
- Important symbols/config: `ConvertUTF*` family, `ConversionResult`, `strictConversion` vs lenient modes, `isLegalUTF8Sequence`, `getUTF8SequenceSize`, `getNumBytesForUTF8`, `findMaximalSubpartOfIllFormedUTF8Sequence`.
- Dependencies: only `ConvertUTF.h`, `assert`, and optional debug printing macro guards.
- Integration role: foundational codec used by multiple support utilities, hashing, BOM conversion wrappers, and parser/tokenizer helpers.
- Risks: pointer-based in/out API is efficient but easy to misuse; caller must size target buffers correctly; strict vs lenient semantics materially change error handling and replacement behavior.
- Study notes: many decode/encode paths use intentional fallthrough switches for speed; `ConvertUTF8toUTF32Partial` is distinct from full conversion and treats truncated input specially.
