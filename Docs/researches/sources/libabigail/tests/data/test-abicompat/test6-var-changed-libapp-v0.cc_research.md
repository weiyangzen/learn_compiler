# Research: sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.cc`
Old provider defining constructors and exporting global pointers `bar` and `foo` initialized to `0`. Its role is the baseline variable ABI counterpart to test6’s consumer. Study note: the globals’ own representation is stable pointer-sized data; the interesting change is in the pointed-to types.
