# Research: sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.cc`
New provider variant grows `S0` and shrinks `S1` while exporting the same globals. Integration role is to trigger compatibility analysis for changed variable types through altered pointee definitions. Risk: null initialization hides runtime effects, so this is primarily a static ABI test.
