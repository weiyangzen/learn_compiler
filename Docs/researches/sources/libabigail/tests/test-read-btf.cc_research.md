# Research: sources/libabigail/tests/test-read-btf.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-btf.cc`
- Purpose: BTF reader tests that round-trip ELF+BTF inputs into ABI XML and compare with checked-in reference XML.
- Important symbols/config: local `in_out_specs[]` names BTF fixtures and selects `SEQUENCE_TYPE_ID_STYLE`. `test_task_btf` derives from shared `read_common::test_task`; `perform()` uses `btf::create_reader`, reads a corpus, normalizes `corp->set_path(spec.in_elf_path)` and clears architecture, serializes to XML, runs `abidw --abidiff --btf`, then diffs the generated XML.
- Dependencies/integration/risks/study notes: most harness mechanics come from `test-read-common.{h,cc}`; this file supplies only BTF-specific reader creation and `--btf` self-checking. The design validates both direct library reading and CLI self-comparison.
