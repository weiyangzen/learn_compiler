# Research: sources/libabigail/tests/data/test-abicompat/test4-soname-changed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test4-soname-changed-app.cc`
Minimal executable calling `func0` from the test4 library. Its only integration role is to depend on the provider by SONAME/export. Risk/study point: the compile comment typo (`bg++`) is incidental; the interesting part is that the app itself is unchanged across SONAME variants.
