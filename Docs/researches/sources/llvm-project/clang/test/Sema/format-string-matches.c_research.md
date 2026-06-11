# Research: sources/llvm-project/clang/test/Sema/format-string-matches.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-string-matches.c`
Deep test for `format_matches` attributes, including malformed attributes, propagation into `printf` checking, compatibility between expected/actual format strings, multiple format kinds (`printf`, `NSString`, `freebsd_kprintf`, `os_log`), positional arguments, modifier-role matching, and attribute merging across redeclarations. Key symbols are `format_str_*`, `cvt_*`, `takes_*`, `accept_*`, and the merge tests. Integration role is extensive: it defines the attribute’s static format-contract model, so risk is high if format-parser internals change.
