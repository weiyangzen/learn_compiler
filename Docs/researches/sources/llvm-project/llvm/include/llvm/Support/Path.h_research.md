# Research: sources/llvm-project/llvm/include/llvm/Support/Path.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Path.h`
- Purpose: large public API for lexical path parsing, normalization, mutation, querying, and temporary/home/config directory discovery across POSIX and Windows path styles.
- Key symbols: `Style`, path iterators (`const_iterator`, `reverse_iterator`), modifiers like `remove_filename`, `replace_extension`, `append`, transforms like `native`, observers like `root_name`, `filename`, `extension`, and predicates like `is_absolute`, `is_relative`.
- Dependencies/integration/risk: depends on `Twine`, iterator utilities, `SmallVectorImpl<char>`, and host-platform conditionals; it is core cross-platform infrastructure for filesystem/path consumers. Risks: APIs are mostly lexical, not filesystem-resolving; `Style::native` is host-dependent; documented behavioral mismatches with `std::filesystem` remain, especially around append semantics.
