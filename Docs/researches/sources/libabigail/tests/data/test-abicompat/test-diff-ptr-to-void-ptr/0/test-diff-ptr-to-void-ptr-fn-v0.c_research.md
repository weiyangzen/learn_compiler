# Research: sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/0/test-diff-ptr-to-void-ptr-fn-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/0/test-diff-ptr-to-void-ptr-fn-v0.c`
Old-side C provider fixture where `foo(int,char,VOID_PTR)` takes `void*` via typedef. It has no logic; its role is to establish the original ABI spelling through a typedef alias. Risk/study point: tools must normalize typedefs but still treat `void*` distinctly from function-pointer types.
