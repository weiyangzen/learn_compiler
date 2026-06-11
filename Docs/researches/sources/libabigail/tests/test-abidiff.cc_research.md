# Research: sources/libabigail/tests/test-abidiff.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-abidiff.cc`
- Purpose: direct library-level diff test for ABIXML/native `.bi` inputs, bypassing the `abidiff` CLI.
- Important symbols/config: `specs[]` lists file pairs and golden reports; uses `guess_file_type` to choose `abixml::read_translation_unit_from_file`, `read_corpus_from_abixml_file`, or `read_corpus_group_from_abixml_file`; computes diff with `show_locs(false)`.
- Dependencies: `abg-tools-utils.h`, `abg-reader.h`, `abg-comparison.h`, `abg-corpus.h`, `test-utils.h`.
- Integration role: validates core reader/diff/report APIs directly, independent of CLI parsing or subprocess behavior.
- Risks: bug visible in second-input corpus-group branch, which reads `first_in_path` instead of `second_in_path`; output dir creation is done once before loop using `specs->out_path`, then again per test.
- Study notes: useful for understanding the three input model layers in libabigail: translation unit, corpus, corpus group.
