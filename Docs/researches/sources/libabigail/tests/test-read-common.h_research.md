# Research: sources/libabigail/tests/test-read-common.h

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-common.h`
- Purpose: shared test harness declarations for reader-based tests.
- Important symbols/config: `InOutSpec` standardizes ELF input, suppression path, public-header path, `type_id_style_kind`, reference ABI XML, generated ABI XML, and extra options. `test_task` holds resolved absolute paths plus helper setters (`set_in_elf_path`, `set_in_suppr_spec_path`, `set_in_public_headers_path`, `set_in_options`, `set_out_abi_path`, `set_in_abi_path`) and declares `serialize_corpus`, `run_abidw`, `run_diff`. `options` currently only models parallelism and an invalid-option string.
- Dependencies/integration/risks/study notes: this header is the abstraction layer used by `test-read-{btf,ctf,dwarf}.cc`. One study point is behavior around `set_out_abi_path()`: it returns `false` when no output path is specified, so callers must distinguish “no output expected” from “setup failed.”
