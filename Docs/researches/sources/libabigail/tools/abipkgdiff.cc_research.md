# Research: sources/libabigail/tools/abipkgdiff.cc

Source group: `group-004749-e8c7b494f41c`
Grouped report: `Docs/researches/groups/group-004749-e8c7b494f41c_research.md`

## `sources/libabigail/tools/abipkgdiff.cc`
- Purpose: high-level package ABI comparator for RPM/DEB/TAR/directories. It extracts package contents, discovers ELF payloads, matches binaries across package sets, and runs ABI comparisons concurrently; it also has a self-check mode that compares binaries against generated ABIXML.
- Important symbols/config: `options` captures package-set inputs, ancillary debug/devel/KABI packages, parallelism, output filtering, and reader tuning. Core abstractions are `package`, `package_set`, `elf_file`, `abi_diff`, and worker tasks `pkg_extraction_task`, `pkg_set_prepare_task`, `compare_task`, and `self_compare_task`.
- Dependencies: relies on `abg-workers` for concurrency, `fts` for directory walking, `abg-tools-utils` for extraction/layout helpers and kernel helpers, libabigail readers/diff/writer APIs for corpus construction, and external shell tools (`rpm2cpio|cpio`, `dpkg -x`, `tar`, `rm -rf`).
- Integration role: this is the package-oriented orchestration layer above `abidiff`-style corpus comparisons. It adds package extraction, devel-header-based private-type suppression, public/private DSO filtering, kernel package special handling, and scheduling heuristics by ELF size.
- Risks: package extraction and cleanup build shell commands by string concatenation with unquoted paths, making them fragile for spaces and unsafe for shell metacharacters. In `compare(...)`, corpus1 gets the full combined suppression set but corpus2 only gets `priv_types_supprs2`, so suppressions are applied asymmetrically. `comparison_done_notify` accumulates global status before classifying each finished task, which can misattribute changed binaries after the first failure/change. Self-check missing-input handling is incomplete, and temp-root state is process-global despite comments about thread-local intent.
- Study notes: userspace and kernel paths diverge sharply. Userspace comparison matches binaries by SONAME or normalized path key; kernel comparison bypasses per-file matching and builds whole-kernel `corpus_group`s via `build_corpus_group_from_kernel_dist_under`.
