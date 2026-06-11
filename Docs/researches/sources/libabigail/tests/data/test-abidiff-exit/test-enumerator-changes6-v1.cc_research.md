# Research: sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes6-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes6-v1.cc`
Variant removes `LAST_ENUMERATOR` and keeps only the numbered members through `SEVENTH_ENUMERATOR`. Integration role is testing deletion of a sentinel-like enumerator. Risk: such removals can be semantically important even if no underlying integral layout changes.
