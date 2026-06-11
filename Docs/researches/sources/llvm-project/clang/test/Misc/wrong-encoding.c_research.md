# Research: sources/llvm-project/clang/test/Misc/wrong-encoding.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/wrong-encoding.c`
Asserts-enabled regression for diagnostics over malformed source encoding and odd byte sequences in comments/literals. No runtime logic. Risk/study: crash-resistance and escaped rendering are the important behaviors.
