# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-3.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-3.c`
- Purpose: negative counterpart ensuring `-mno-backchain` omits the `"backchain"` IR attribute.
- Important symbols: trivial `foo`.
- Configuration: driver mode, `s390x-linux`, emit LLVM IR.
- Dependencies: same option plumbing path as the positive test.
- Integration role: verifies explicit disable wins and avoids stale attribute emission.
- Risks: only checks absence, so it would not catch an incorrect alternative encoding of the same policy.
- Study notes: minimal but important for option override behavior.
