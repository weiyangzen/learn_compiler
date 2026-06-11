# Research: sources/llvm-project/clang/test/Misc/wrong-encoding2.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/wrong-encoding2.c`
Another malformed-encoding no-crash test with `-fmessage-length=100`. Single long garbage string literal is enough to exercise diagnostic formatting. Risk/study: absence of assertion failures is the contract.
