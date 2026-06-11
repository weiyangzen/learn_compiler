# Research: sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.c`
Baseline C provider implementing `float add(float,float)` and `print(const struct Student)`. Important dependency is the shared header; runtime dependency is `stdio` for `printf`. Study note: this old ABI combines scalar return and by-value struct passing.
