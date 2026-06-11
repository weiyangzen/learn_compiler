# Research: sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.cc`
Incompatible provider implementation changing getter return types to pointers: `int*` and `char*`. Integration role is to preserve names/concepts while changing ABI-relevant function types. Risk: consumer code built against value-returning accessors cannot safely bind to these symbols.
