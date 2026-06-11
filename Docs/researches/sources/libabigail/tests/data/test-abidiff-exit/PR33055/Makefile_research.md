# Research: sources/libabigail/tests/data/test-abidiff-exit/PR33055/Makefile

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR33055/Makefile`
Self-contained build script generating `old-lib.so` and `new-lib.so` from one source via `-DNEW_VERSION`, then comparing them with `abidiff`. Important config is `CXXFLAGS=-g -fPIC` and shared linking through `LDFLAGS`. Risk/study point: this fixture encodes the comparison workflow itself, so macro-controlled ABI drift is explicit and reproducible.
