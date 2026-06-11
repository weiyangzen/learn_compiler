# Research: sources/llvm-project/clang/test/Analysis/CFContainers-invalid.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/CFContainers-invalid.c`
No-crash analyzer regression for the CoreFoundation container pointer-sized-values checker when CF APIs are declared with unexpected signatures. It purposely gives underspecified `CFArrayCreate`/`CFDictionaryCreate`/`CFSetCreate` declarations; the value is robustness against malformed API models, not semantic checking.
