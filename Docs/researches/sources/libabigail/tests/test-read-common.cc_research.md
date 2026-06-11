# Research: sources/libabigail/tests/test-read-common.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-common.cc`
- Purpose: shared implementation for CTF/BTF/DWARF reader tests.
- Important symbols/config: `test_task::serialize_corpus()` writes a `corpus_sptr` using `xml_writer::create_write_context`, `set_type_id_style`, `set_write_undefined_symbols(false)`, and `write_corpus`. `run_abidw()` executes `tools/abidw --abidiff` against the original ELF, optionally adding `--headers-dir ... --drop-private-types` and `spec.options`. `run_diff()` compares generated XML to reference XML. `run_tests()` builds a worker queue, schedules tasks through a callback, waits, and reports stored `error_message`s.
- Dependencies/integration/risks/study notes: central dependency hub for `abg-workers`, XML writer APIs, and `test-utils`. Visible rough edges: `serialize_corpus()` reports “failed to read” when it actually failed to open an output file; help parsing accepts `"--h"` instead of `"-h"`; several types (`vector`, `ostream`) rely on transitive namespace imports, which makes the code less self-contained.
