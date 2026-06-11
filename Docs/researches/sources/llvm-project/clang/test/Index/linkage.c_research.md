# Research: sources/llvm-project/clang/test/Index/linkage.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/linkage.c`
Linkage-classification test for `External`, `Internal`, and `NoLinkage`. It spans enums, globals, `static` vars/functions, parameters, locals, function-pointer parameters, and a block-scope `extern int test2;` shadowing a file-scope `static int test2;`. Study note: the duplicated `test2` checks verify that block-scope redeclaration preserves the underlying internal linkage classification.
