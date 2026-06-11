# Research: sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.h`
Updated header reflecting changed layouts for `S0` and `S1` while preserving `bar`/`foo` declarations. This isolates type drift from symbol-surface drift. Study note: it mirrors test5 but for exported variables rather than function parameters.
