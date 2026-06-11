# Research: sources/libabigail/tests/test-abidiff-exit.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-abidiff-exit.cc`
- Purpose: verifies `abidiff` exit codes and textual reports across a very large regression matrix.
- Important symbols/config: `InOutSpec` carries pair paths, optional suppression/header/debug/additional-binary dirs, CLI options, expected `abidiff_status`, and golden outputs; `do_prefix_strings` prefixes source roots; `main()` composes `abidiff` command with `--debug-info-dir*`, `--headers-dir*`, `--added-binaries-dir*`, `--suppressions`.
- Dependencies: `abg-tools-utils.h`, `test-utils.h`, built `tools/abidiff`, external `diff`, compile-time `WITH_BTF`.
- Integration role: central exit-status regression suite for ABI change classification, filtering, suppressions, alternate debug layout, headers-dir support, BTF/ABI/XML inputs, and many historical bug cases.
- Risks: shell command assembly is string-based and unquoted; duplicate entries exist in the table for some region tests; clearing of debug-dir vectors is incomplete before reuse could be worth checking closely when reading the code.
- Study notes: this file is best read as a specification of `abidiff` semantics; the code around the table is mostly command construction and result bookkeeping.
