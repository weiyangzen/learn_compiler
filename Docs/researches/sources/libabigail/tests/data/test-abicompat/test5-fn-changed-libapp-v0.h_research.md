# Research: sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v0.h`
Old public header defining `S0{int}` and `S1{int,unsigned char}` plus `bar(S0*)` and `foo(S1*)`. This is the full consumer-visible contract. Study note: both struct layout and function parameter pointee types are meant to drift in v1.
