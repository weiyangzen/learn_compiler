# Research: sources/llvm-project/clang/include/clang/AST/CharUnits.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/CharUnits.h`
Purpose: opaque arithmetic type for sizes/offsets/alignment in target character units rather than raw bytes/bits. It provides arithmetic, comparisons, alignment helpers, and `DenseMapInfo` integration while keeping representation as `int64_t`. Integration role: this is pervasive low-level ABI/layout plumbing, used anywhere AST code tracks offsets or alignments portably. Risks/study notes: the comments correctly warn not to assume 8-bit bytes, but `getAsAlign` / `getAsMaybeAlign` still lean on LLVM alignment types with stronger assumptions; also, `isPowerOfTwo()` claims zero is not a power of two, but the visible implementation would return true for zero, which is a notable inconsistency to verify against callers or implementation fixes.
