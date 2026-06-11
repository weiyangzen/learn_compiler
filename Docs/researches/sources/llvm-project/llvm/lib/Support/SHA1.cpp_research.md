# Research: sources/llvm-project/llvm/lib/Support/SHA1.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SHA1.cpp`
- Private SHA-1 implementation with fully unrolled rounds (`r0`..`r4`), endian-aware block loading, and state methods `init`, `update`, `pad`, `final`, `result`, and static `hash`.
- Depends on `ArrayRef`, `StringRef`, `Endian`, and `SwapByteOrder`; `update(StringRef)` just reinterprets bytes, and `result()` snapshots/restores state so callers can query without consuming the hasher.
- Risks/study notes: padding code explicitly writes only 32 useful length bits and zeroes the upper bytes, so very large inputs are a visible limitation; this is legacy hash utility code, not modern cryptographic guidance.
