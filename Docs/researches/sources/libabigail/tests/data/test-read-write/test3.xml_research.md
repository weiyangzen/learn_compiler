# Research: sources/libabigail/tests/data/test-read-write/test3.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test3.xml`
Minimal fixture for qualified type serialization. It defines base type `int` plus `const`, `const volatile`, and `volatile` qualified variants, each with hashes and IDs. Integration role is validating that type qualifiers round-trip distinctly; main risk is conflating qualifier combinations or regenerating hashes inconsistently.
