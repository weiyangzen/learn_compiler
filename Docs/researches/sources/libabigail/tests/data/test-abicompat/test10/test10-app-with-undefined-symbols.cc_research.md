# Research: sources/libabigail/tests/data/test-abicompat/test10/test10-app-with-undefined-symbols.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test10/test10-app-with-undefined-symbols.cc`
Consumer app instantiating `some_type` and calling its accessor methods, leaving those member-function symbols undefined until link/load against the provider library. It depends on the v0-style header contract. Study note: this targets C++ method ABI, not free-function ABI.
