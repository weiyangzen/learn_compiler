# Research: sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v0.cc`
Baseline global-variable fixture exporting `v0` of `S0{int,char}` and `v1` of `S1{char,int}`. Integration role is to test changed variable type reporting rather than symbol removal. Risk: both member order and aggregate padding are part of the ABI.
