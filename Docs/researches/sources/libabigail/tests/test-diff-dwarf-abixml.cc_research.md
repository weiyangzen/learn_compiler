# Research: sources/libabigail/tests/test-diff-dwarf-abixml.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-diff-dwarf-abixml.cc`
- Purpose: compares an ELF/DWARF binary directly against an ABIXML file using the `abidiff` CLI.
- Important symbols/config: `InOutSpec` carries ELF path, ABI path, golden report, output path; command adds `--no-default-suppression --no-architecture`.
- Dependencies: built `tools/abidiff`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: validates cross-format comparison consistency between DWARF-derived and XML-derived ABI representations.
- Risks: only rejects statuses flagged as “error”; ABI-change statuses are accepted, so correctness depends entirely on report diffing.
- Study notes: this is the CLI counterpart to the more library-centric diff tests.
