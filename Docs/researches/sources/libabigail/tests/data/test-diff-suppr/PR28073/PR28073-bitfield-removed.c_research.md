# Research: sources/libabigail/tests/data/test-diff-suppr/PR28073/PR28073-bitfield-removed.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/PR28073/PR28073-bitfield-removed.c`
Reference file for bitfield-removal suppression tests. `struct bigstruct` has no bitfields, just `name[128]` and `other`; `access_bigstruct` anchors it. Integration role: compare against the conditional-bitfield fixture.
