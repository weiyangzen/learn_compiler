# Research: sources/llvm-project/clang/test/SemaCXX/attr-no-sanitize.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-no-sanitize.cpp`
Purpose: exercise the generic `no_sanitize` attribute’s argument parsing, AST dump/print output, supported sanitizer string collection, and warnings for unknown or global-variable use. It integrates parser, AST serialization, and pretty-printing paths; the key study point is that string arguments are preserved even when warned as unknown.
