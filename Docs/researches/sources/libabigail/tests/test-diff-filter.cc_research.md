# Research: sources/libabigail/tests/test-diff-filter.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-diff-filter.cc`
- Purpose: large concurrent regression harness for `abidiff` report filtering, redundancy handling, harmless/leaf modes, and many bug-specific cases.
- Important symbols/config: `InOutSpec` includes ELF pair, raw `abidiff` options, golden/output paths; `test_task` executes each case in a worker queue sized by `get_number_of_threads()`.
- Dependencies: `abg-workers.h`, `abg-tools-utils.h`, `test-utils.h`, built `tools/abidiff`, external `diff`; optional `WITH_CTF`.
- Integration role: stress-tests CLI filtering/reporting behavior at scale while parallelizing expensive subprocess work.
- Risks: many spec strings have trailing spaces in paths/report names; `diff_cmd` is only populated on mismatch, not on command failure; shell command strings are unquoted.
- Study notes: the spec table effectively documents the filter option matrix: `--harmless`, `--leaf-changes-only`, `--redundant`, `--no-added-syms`, `--impacted-interfaces`, `--ctf`, etc.
