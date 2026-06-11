# Research: sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths.c`
- Purpose: same embedded MachO header-search test, but for builds where libc++ is not the default C++ stdlib.
- Important config: verifies no libc++ path for plain C++ unless `-stdlib=libc++` is requested; otherwise mirrors the embedded include path behavior.
- Integration role: documents how CLANG default stdlib configuration affects the embedded MachO driver.
- Risk/study note: this and the libcxx-specific variant together encode build-configuration-dependent expectations.
