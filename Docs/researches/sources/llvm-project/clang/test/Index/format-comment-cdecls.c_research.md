# Research: sources/llvm-project/clang/test/Index/format-comment-cdecls.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/format-comment-cdecls.c`
Exercises comment-to-XML declaration rendering for many C declaration forms: free functions, `extern`/`static` vars, local vars, initialized globals, `typedef`, `struct`/`enum` members, and Apple block declarations. Important config is `c-index-test -test-load-source all -comments-xml-schema=... -target x86_64-apple-darwin10`; integration role is libclang comment XML normalization, with `CHECK`s proving the exact `<Declaration>` string shape. Risk/study note: output intentionally canonicalizes spelling, including stripped parameter names in block types and normalized block-literal bodies.
