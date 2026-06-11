# Research: sources/llvm-project/clang/test/AST/attr-annotate-type.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-annotate-type.c`
Confirms AST dump includes `[[clang::annotate_type]]` in printed type strings for variables and pointers. Comments note a known limitation: attribute arguments are not printed, so this is coverage for presence/placement rather than full fidelity.
