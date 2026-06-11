# Research: sources/llvm-project/clang/test/ExtractAPI/macro_doc_comments.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/macro_doc_comments.c`
Focused regression for macro documentation attachment. It uses `--emit-sgf-symbol-labels-for-testing` and `FileCheck` to prove doc comments attach to ordinary macros, block comments, function-like macros, and trailing `///<` comments, while plain `//` comments and undocumented macros do not produce a `docComment` key. Risk: comment classification around macros is parser-sensitive and historically easy to regress.
