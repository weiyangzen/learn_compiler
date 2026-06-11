# Research: sources/llvm-project/clang/test/AST/attr-counted-by-late-parsed-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-counted-by-late-parsed-struct-ptrs.c`
Late-parse attribute regression for `__counted_by` on struct member pointers with `-fexperimental-late-parse-attributes`. It shows the successful decl-attribute case, including anonymous-struct `IndirectFieldDecl` resolution to `count`, and explicitly documents that type-position parsing is still missing; role is both regression coverage and executable documentation of current limits.
