# Research: sources/libabigail/tests/data/test-abidiff/test-PR27616-v1.xml

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-PR27616-v1.xml`
Purpose: same logical corpus fixture as v0, but the inner `abi-corpus` is self-closed. Important configuration is unchanged: path `vmlinux` and architecture `elf-arm-aarch64`. Integration role is to confirm that parser/diff logic treats the two XML serializations equivalently. Risk/study note: any observed diff here would likely indicate XML canonicalization or parser-state bugs rather than ABI-model differences.
