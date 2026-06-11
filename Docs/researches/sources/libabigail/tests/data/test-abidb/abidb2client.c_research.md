# Research: sources/libabigail/tests/data/test-abidb/abidb2client.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidb/abidb2client.c`
Tiny client importing `foobar(float)` and printing its integer result. Integration role is to compare a consumer against good/bad provider ABIs in database-oriented tests. Risk: argument type mismatches are easy to diagnose here because the contract is single-function and scalar-only.
