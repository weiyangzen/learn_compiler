# Research: sources/libabigail/tools/abicompat.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tools/abicompat.cc`
- Purpose: CLI tool that checks whether an application remains ABI-compatible with a library across versions, or in “weak mode” whether one library’s provided interfaces match what an application expects.
- Important symbols/config: `options` models CLI state including debug-info roots, suppressions, redundancy/location toggles, SONAME handling, weak mode, and optional CTF/BTF reader selection. `create_diff_context()` configures reporting and loads suppressions. `read_corpus()` abstracts ELF/XML corpus loading, using `create_best_elf_based_reader` for ELF and `abixml::create_reader` for XML. `perform_compat_check_in_normal_mode()` filters both library corpora down to symbols undefined by the app before diffing `lib1` vs `lib2`; `perform_compat_check_in_weak_mode()` compares expected undefined functions/variables against provided ones in both directions and reports type diffs via `fn_change` / `var_change`.
- Dependencies/integration/risks/study notes: this is a major integration point between tools-utils, corpus loading, suppression handling, and comparison/reporting APIs. Visible risks: CLI parsing is permissive and precedence-based; `--list-undefined-symbols` only prints undefined function symbols despite its name/help text; `opts.unknow_option` is a cosmetic typo; and `fail_no_debug_info` is enforced asymmetrically for `app`/`lib2` vs `lib1` (for `lib1` it prints an error but does not immediately return).
