# Research: sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes5-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes5-v1.cc`
Variant removes `SIXTH_ENUMERATOR` and `SEVENTH_ENUMERATOR`, leaving `LAST_ENUMERATOR` after `FIFTH_ENUMERATOR`. Integration role is enumerator removal with sentinel retention. Risk: deletions may break consumers relying on symbolic values.
