# Research: sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-err.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-err.c`
Negative parser/validator for `target("branch-protection=...")` on Thumbv7-M. It exercises malformed specs, empty components, misplaced `leaf`, invalid `bkey`, and unsupported token spelling. Integration is attribute-string parsing for ARM branch-protection suboptions.
