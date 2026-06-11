# Research: sources/llvm-project/clang/test/lit.site.cfg.py.in

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/lit.site.cfg.py.in`
- Purpose: CMake template that materializes site-local `lit` configuration for the Clang test suite.
- Important symbols/configuration: fills `config.llvm_*`, `config.clang_*`, build toggles (`clang_enable_cir`, `clang_staticanalyzer`, `enable_shared`, `have_llvm_driver`, etc.), tool/library paths, triples, and executable paths.
- Dependencies/integration: consumes many `@VAR@` substitutions from the CMake configure step, initializes `lit.llvm`, then delegates to `test/lit.cfg.py`.
- Risks/study notes: this file is the contract between build configuration and test behavior; any stale or mismatched substitution here will cascade into incorrect feature gating in `lit.cfg.py`.
