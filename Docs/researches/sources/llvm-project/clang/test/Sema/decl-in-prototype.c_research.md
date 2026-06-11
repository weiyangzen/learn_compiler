# Research: sources/llvm-project/clang/test/Sema/decl-in-prototype.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/decl-in-prototype.c`
C17 `-verify` test for declarations introduced inside function prototypes/parameter lists. Key symbols are `SA`, `f1`-`f12`, nested `enum`/`struct` tags, and forward uses like `struct S` / `enum E8`; it depends only on Clang’s prototype-scope tag handling, and its integration role is to lock warnings/errors for non-leaking tags plus name visibility edge cases. Risk: highly diagnostic-text-sensitive, especially for duplicate tag/redefinition wording; study note: prototype-scope tags are intentionally usable only within the declarator/function body context shown here.
