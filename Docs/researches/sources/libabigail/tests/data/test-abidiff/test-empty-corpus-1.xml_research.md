# Research: sources/libabigail/tests/data/test-abidiff/test-empty-corpus-1.xml

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-empty-corpus-1.xml`
Equivalent empty-corpus fixture using explicit open/close tags. Important configuration is the same `elf-arm-aarch64` architecture and empty `abi-corpus`; integration role is parser tolerance for syntactic variants of empty corpora. Risk: any behavioral difference versus `test-empty-corpus-0.xml` would indicate XML-shape sensitivity instead of semantic parsing.
