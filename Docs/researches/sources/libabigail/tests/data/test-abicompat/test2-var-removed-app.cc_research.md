# Research: sources/libabigail/tests/data/test-abicompat/test2-var-removed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test2-var-removed-app.cc`
Tiny consumer referencing external `global_var1` and returning it. It exists to make variable removal observable from an application ABI perspective. Risk/study point: unlike function fixtures, this exercises data-symbol dependencies.
