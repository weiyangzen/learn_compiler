# Research: sources/libabigail/tests/test-alt-dwarf-file.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-alt-dwarf-file.cc`
- Purpose: tests `abidw` handling of alternate DWARF debug info files and related validation modes.
- Important symbols/config: each `InOutSpec` provides ELF path, debug info dir, extra `abidw` options, and golden report; options include `--check-alternate-debug-info-base-name`, `--check-alternate-debug-info`, and `--abidiff`.
- Dependencies: built `tools/abidw`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: covers split/alternate debug-info lookup behavior, including real-world regression fixtures like GIMP and libstdc++.
- Risks: pure subprocess/string-shell harness; failures only indicate command or diff mismatch, not which subfeature failed internally.
- Study notes: the key input dimension is `--debug-info-dir`; this is the harness to inspect when studying alt-debug-file support.
