# Research: sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/1/test-diff-ptr-to-void-ptr-fn-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/1/test-diff-ptr-to-void-ptr-fn-v1.c`
New-side provider variant where the third parameter becomes `PTR_TO_FN`, i.e. `void (*)(...)`. This isolates a pointer-kind change while keeping the rest of the signature stable. Risk: `NULL` may still compile at call sites, but the ABI and type semantics are different.
