# Research: sources/libabigail/tests/test-diff-pkg.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-diff-pkg.cc`
- Purpose: comprehensive package-level regression harness for `abipkgdiff` across directory packages, tarballs, RPM/DEB inputs, optional debuginfo/devel packages, suppressions, self-checks, and CTF variants.
- Important symbols/config: `InOutSpec` holds main package paths, CLI options, suppression path, optional debug/devel package paths for both sides, and golden/output reports; `test_task` expands comma-separated debug package lists into repeated `--d1/--d2` args and adds `--devel1/--devel2`.
- Dependencies: `config.h` feature macros (`WITH_TAR`, `WITH_RPM`, `WITH_RPM_ZSTD`, `WITH_DEB`, `WITH_CTF`, `WITH_SYMLINKS_KEPT_IN_DIST`), `abg-workers.h`, `abg-tools-utils.h`, `test-utils.h`, built `tools/abipkgdiff`, external `diff`.
- Integration role: this is the package-comparison acceptance suite and one of the main end-to-end specs for `abipkgdiff` behavior under real packaging ecosystems.
- Risks: shell command strings are large and unquoted; `split_string(..., ", ", ...)` assumes a specific separator format in debug package lists; unlike `test-diff-filter`, command-failure diagnostics are sparse and `diff_cmd` is never set.
- Study notes: the table is the important artifact here; it encodes supported packaging modes, expected suppression-merging rules, and distro-specific regression fixtures across RPM/DEB/CTF.
