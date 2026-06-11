# Research: sources/libabigail/tests/data/test-abidiff/test-PR27616-v0.xml

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-PR27616-v0.xml`
Purpose: minimal serialized ABI corpus-group fixture for XML parsing/regression coverage. It defines an `abi-corpus-group` and a nested `abi-corpus` for `vmlinux`, both tagged `architecture='elf-arm-aarch64'`, with explicit open/close tags rather than self-closing syntax. Dependencies are libabigail’s XML reader and its normalization of structurally empty corpus nodes. Study note: this is effectively a syntax-shape baseline, not a semantic ABI dataset.
