# Research: sources/libabigail/tools/abidiff.cc

Source group: `group-004749-e8c7b494f41c`
Grouped report: `Docs/researches/groups/group-004749-e8c7b494f41c_research.md`

## `sources/libabigail/tools/abidiff.cc`
- Purpose: CLI entry point for ABI comparison between two inputs. It accepts native ABIXML translation units, ABIXML corpora/groups, ELF/archives, and can promote binaries into `corpus_group`s by adding explicit binaries or discovered dependencies before running `compute_diff`.
- Important symbols/config: `options` is the full CLI state carrier; `parse_command_line` maps switches into reporting/filtering behavior; `set_diff_context_from_opts` wires output, category filtering, suppression loading, header-derived suppressions, and reporting flags into `comparison::diff_context`; `set_suppressions` applies early read-time suppressions to `fe_iface` readers.
- Dependencies: heavy use of `abg-tools-utils` for file typing, suppression generation, default suppressions, and corpus-group construction; frontend selection goes through `create_best_elf_based_reader` with DWARF/CTF/BTF depending on compile flags; diffs are computed via `comparison::compute_diff`.
- Integration role: this is the main “ABI diff” front-end that bridges CLI flags to libabigail’s readers, suppression engine, diff engine, and corpus-group comparison paths. It also exposes debugging/report-shaping switches that other tools mirror.
- Risks: `--no-assume-odr-for-cplusplus` incorrectly disables `leverage_dwarf_factorization` instead of `assume_odr_for_cplusplus`; `--add-binaries{1,2}` uses `if (s.find(','))`, which mishandles comma detection; when synthesizing `g2`, it mistakenly adds `c1` instead of `c2`; `handle_error` always reports `opts.file1`, even for second-file failures, and prints both debug-root hint blocks unconditionally.
- Study notes: the control flow splits into three compare modes: translation-unit diff, corpus diff, and corpus-group diff. Header lists and KMI whitelists affect both read-time pruning and report-time suppression, so behavior depends on where suppression is injected.
