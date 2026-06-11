# Research: sources/libabigail/tools/abilint.cc

Source group: `group-004749-e8c7b494f41c`
Grouped report: `Docs/researches/groups/group-004749-e8c7b494f41c_research.md`

## `sources/libabigail/tools/abilint.cc`
- Purpose: validation/round-trip tool for ABI inputs. It reads translation units, corpora, corpus groups, or ELF inputs, writes the in-memory form back out, and can optionally run a textual `diff -u` between original XML input and rewritten output.
- Important symbols/config: `options` selects stdin vs file input, translation-unit mode, suppressions, header-derived suppression, CTF reader choice, and `--diff`. `set_reader_options` pushes suppression state and logging into whichever `fe_iface` is reading.
- Dependencies: uses ABIXML readers/writers for native inputs, DWARF/CTF readers for ELF, `guess_file_type` to branch parsing, and an external `system("diff -u ...")` for text comparison.
- Integration role: this is a sanity-check tool for libabigail’s parsers/serializers and a lightweight inspection utility for ABI XML and ELF-derived corpora.
- Risks: `maybe_check_suppression_files` reports tool name `"abidiff"` instead of `"abilint"`. Missing operand handling for `--suppressions` sets `wrong_option` but still returns success, so main does not treat it as a parse failure. ELF archives can be read, but the write-back branch only emits for XML corpora/groups and plain ELF, not `FILE_TYPE_AR`. Error text for missing debug info suggests `--debug-info-dir1`, which is not this tool’s option.
- Study notes: the optional `WITH_SHOW_TYPE_USE_IN_ABILINT` path adds type-usage graph inspection facilities. In the visible snippet, the final `abixml_read_ctxt` reference is not defined locally, so that feature depends on unseen context or is a potential conditional-build hazard.
