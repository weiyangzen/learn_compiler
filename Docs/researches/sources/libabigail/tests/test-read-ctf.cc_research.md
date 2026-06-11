# Research: sources/libabigail/tests/test-read-ctf.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-ctf.cc`
- Purpose: CTF reader regression suite, parallelized through `read_common`.
- Important symbols/config: `in_out_specs[]` covers many fixture types: plain binaries, shared libs, enums, ambiguous structs, conflicting type symbols, callbacks, arrays, Linux modules, aliasing, fallback behavior, bitfields, and header-filtered cases. `test_task_ctf::perform()` uses `ctf::create_reader`, disables undefined-interface loading with `rdr->options().load_undefined_interfaces = false`, normalizes corpus metadata, serializes, self-checks through `run_abidw()`, then diffs.
- Dependencies/integration/risks/study notes: depends on `abg-ctf-reader` plus the shared read harness. The inline fixture table is the real coverage surface; reading it is the fastest way to understand supported CTF edge cases and fallback expectations.
