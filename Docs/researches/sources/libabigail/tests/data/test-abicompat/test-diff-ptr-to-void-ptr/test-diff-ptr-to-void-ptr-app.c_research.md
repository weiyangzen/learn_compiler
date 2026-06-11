# Research: sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/test-diff-ptr-to-void-ptr-app.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/test-diff-ptr-to-void-ptr-app.c`
Consumer app compiled against the old declaration `foo(int,char,void*)` and calling it with `NULL`. Integration-wise it supplies the application side for `abicompat`; the key dependency is only the imported `foo` symbol. Study note: this is a good minimal case for “source-compatible call, ABI-incompatible callee type”.
