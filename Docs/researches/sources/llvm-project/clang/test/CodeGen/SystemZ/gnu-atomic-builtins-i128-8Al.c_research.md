# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i128-8Al.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i128-8Al.c`
- Purpose: same GNU `__atomic_*` surface as the aligned variant, but for default 8-byte-aligned `__int128`.
- Important symbols: same `f1`-`f20` matrix and global operands.
- Configuration: `-O1`; comments note historical optimization differences after a MemCpyOpt change.
- Dependencies: same atomic IR operations, but with alignment `8` instead of `16`.
- Integration role: documents that Clang still emits first-class 128-bit atomic IR even when source alignment is 8 on this target/test setup.
- Risks: the file header says “resulting in libcalls,” but visible checks expect direct atomic IR; that mismatch is a study hazard and suggests historical drift in comments.
- Study notes: treat the checks, not the stale comment, as authoritative.
