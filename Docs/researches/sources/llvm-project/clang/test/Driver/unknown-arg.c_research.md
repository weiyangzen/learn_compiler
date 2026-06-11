# Research: sources/llvm-project/clang/test/Driver/unknown-arg.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unknown-arg.c`
Large diagnostic matrix for unknown-argument handling across `clang`, `clang_cl`, `cc1as`, and integrated-tool selection. Key behaviors include hard errors vs ignored warnings, did-you-mean suggestions, `-Werror=unknown-argument`, `-Wno-unknown-argument`, and special joined-`-o` typo warnings. High-value regression coverage because diagnostic wording and mode-specific policy are easy to break.
