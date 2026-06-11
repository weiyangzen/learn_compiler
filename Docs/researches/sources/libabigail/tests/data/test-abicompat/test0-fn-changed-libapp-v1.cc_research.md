# Research: sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v1.cc`
New provider variant grows `S0`..`S3`, reorders `fun0` before factories, and comments out `fun2`/`fun3` so those exports disappear. It still preserves the consumer-used `create_*`, `destroy`, `fun0`, and `fun1` surface. Risk: even when referenced signatures stay textually identical, changed pointee/reference layouts still matter for ABI consumers.
