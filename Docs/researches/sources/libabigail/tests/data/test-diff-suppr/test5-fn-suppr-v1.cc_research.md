# Research: sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v1.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v1.cc`
Purpose: changed-layout version of the prior C++ overload test. `S` gets a leading `char m0`, changing size/alignment/padding while leaving both `bar` overload names stable; study note is that pointer and by-value uses exercise different ABI sensitivity.
