# Research: sources/llvm-project/clang/test/Driver/fpatchable-function-entry.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fpatchable-function-entry.c`
Validates parsing of `-fpatchable-function-entry=` across many targets, including optional offset and section name components, AIX rejection, malformed input rejection, and incompatibility with `-fxray-instrument`. ABI/tooling relevance is high because it controls patchable prologue emission and extra metadata flags like `-fpatchable-function-entry-offset=`.
