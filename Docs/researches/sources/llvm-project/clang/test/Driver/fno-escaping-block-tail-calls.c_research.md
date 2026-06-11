# Research: sources/llvm-project/clang/test/Driver/fno-escaping-block-tail-calls.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fno-escaping-block-tail-calls.c`
Covers precedence between `-fescaping-block-tail-calls` and `-fno-escaping-block-tail-calls`. The driver is expected to emit only the disabling flag when that is the last effective option; otherwise no explicit negative flag appears.
