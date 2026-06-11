# Research: sources/libabigail/tests/data/test-write-read-archive/test0.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-write-read-archive/test0.xml`
Minimal archive round-trip fixture with a single top-level `int` type and `version='1.0'`. It validates the archive writer/reader can preserve the smallest legal `abi-instr`. Risk is low; it mainly guards against regressions in document framing.
