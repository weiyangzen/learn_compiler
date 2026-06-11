# Research: sources/llvm-project/llvm/lib/Analysis/HashRecognize.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/HashRecognize.cpp`
- Purpose: loop analysis that recognizes unoptimized CRC-style polynomial hash kernels over GF(2^n), then extracts the generating polynomial and can synthesize the classic 256-entry Sarwate lookup table.
- Important symbols:
  - Structural helpers: `containsUnreachable`, `isConditionalOnXorOfPHIs`, `isBigEndianBitShift`.
  - `RecurrenceInfo` models simple and conditional recurrences and captures the XOR-with-constant “generator polynomial” case via `ExtraConst`.
  - Main API: `HashRecognize::recognizeCRC`, `genSarwateTable`, `getResult`, `print`.
  - Result object: `PolynomialInfo` stores trip count, initial value, polynomial, computed value, endianness, and optional auxiliary input.
- Dependencies:
  - Loop analyses: `Loop`, `ScalarEvolution`, `SCEVPatternMatch`, `LoopStandardAnalysisResults`.
  - IR matching/value reasoning: `PatternMatch`, `ValueTracking`, `KnownBits`, `ConstantRange`, `APInt`.
- Integration role:
  - Consumes canonical loop analyses and exposes a printer pass for diagnostics.
  - Intended as a recognizer feeding later optimization opportunities rather than transforming code directly here.
- Risks/quirks visible here:
  - Very strict structural matcher: loop must be innermost, single-block, have a latch/exit/canonical IV, and a small constant trip count divisible by 8.
  - Bit-shift direction is inferred from SCEV as multiply/divide by 2, not just literal IR shift opcodes.
  - `containsUnreachable` effectively requires the latch’s instruction set to be fully explained by the recognized use-def roots; stray instructions reject the match.
- Study notes:
  - Big-endian vs little-endian is encoded as the direction of the bit recurrence and by how the significant-bit test is formed.
  - If both simple and conditional recurrences exist, the matcher also insists they are intertwined through an XOR of the two PHIs.
