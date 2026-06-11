# Research: sources/llvm-project/clang/test/lit.cfg.py

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/lit.cfg.py`
- Purpose: main `lit` suite configuration for Clang tests; defines test discovery, tool substitutions, environment, and feature gates.
- Important symbols/configuration: `config.test_format` selects internal vs external shell via `LIT_USE_INTERNAL_SHELL`; `config.suffixes` enumerates test file kinds; `config.excludes` prunes helper dirs; many `config.available_features.add(...)` gates tests on platform/build capabilities.
- Dependencies/integration: relies on `lit`, `lit.llvm`, `llvm_config`, CMake-populated `config.*` values from site config, and just-built tools in `config.clang_tools_dir`/`config.llvm_tools_dir`; wires substitutions like `%src_dir`, `%normalize_sarif`, `%hmaptool`, `%deps-to-rsp`.
- ABI/binary-tooling relevance: probes real tool executables (`clang-repl`, `spirv-val`, analyzer tools) and target triples; feature flags such as `LP64`, `clang-target-64-bits`, `static-libs`, `plugins`, `llvm-driver`, `cir-enabled` affect binary-sensitive tests.
- Risks/study notes: `sys.platform` is referenced before any top-level `import sys`, so this file assumes `sys` is injected elsewhere or has a latent `NameError`; platform-specific subprocess probing is side-effectful and can make test capability detection brittle.
