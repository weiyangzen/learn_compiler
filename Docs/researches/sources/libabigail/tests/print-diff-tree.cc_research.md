# Research: sources/libabigail/tests/print-diff-tree.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/print-diff-tree.cc`
- Purpose: small CLI utility to read two ELF files, compute a corpus diff with libabigail, and print the diff tree for inspection/debugging.
- Important symbols/config: `options` struct, `parse_command_line`, flags `--categorize-redundancy` and `--apply-filters`; `main()` calls `dwarf::read_corpus_from_elf`, `compute_diff`, `apply_filters_and_categorize_diff_node_tree`, and `print_diff_tree`.
- Dependencies: `abg-comparison.h`, `abg-dwarf-reader.h`, DWARF frontend status codes, libabigail diff/corpus APIs.
- Integration role: developer-facing test/debug binary for examining diff-tree structure and filter/redundancy behavior outside the higher-level test harnesses.
- Risks: `opts.apply_filters` does not select a different path from `categorize_redundancy`; both trigger the same helper; no quoting/escaping for paths; returns generic `1` on most failures.
- Study notes: the two overloads at file end are convenience wrappers forwarding to `std::cout`; the core logic is the ELF-to-corpus-to-diff pipeline.
