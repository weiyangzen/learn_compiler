# Research: sources/llvm-project/clang/test/AST/attr-target-ast.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-target-ast.c`
Very small dump regression ensuring malformed/combined `target("arch=hiss,arch=woof")` strings do not surface raw architecture names in AST output. Its role is negative coverage for target attribute canonicalization/filtering.
