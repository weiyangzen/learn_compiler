# Research: sources/libabigail/tests/test-types-stability.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-types-stability.cc`
- Purpose: end-to-end IR stability test. It asserts that ELF/DWARF -> IR -> ABI XML -> IR round-tripping does not introduce semantic diffs.
- Important symbols/config: `elf_paths[]` lists the regression corpus. `test_task::perform()` shells out to `tools/abidw --abidiff`, once normally and once with `--no-write-default-sizes`; `main()` schedules both variants per input through the worker queue.
- Dependencies/integration/risks/study notes: integration is entirely via the `abidw` CLI. The test is intentionally coarse-grained: any non-zero exit becomes an “IR stability issue.” As with other shell-based harnesses, arguments are concatenated without quoting.
