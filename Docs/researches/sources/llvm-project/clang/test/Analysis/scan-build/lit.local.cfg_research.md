# Research: sources/llvm-project/clang/test/Analysis/scan-build/lit.local.cfg

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/lit.local.cfg`
Purpose: local lit configuration for `scan-build` tests. It defines how `%scan-build` expands and marks the suite unsupported on platforms lacking Perl or on Windows.

Important symbols/configuration: `config.test_format = lit.formats.ShTest(use_lit_shell == "0")`; `%scan-build` substitution composes `perl`, the source-tree `scan-build` script, and `--use-analyzer=<clang_path>`. `clang_path` prefers `config.clang` unless the LLVM driver wrapper is in use, in which case it resolves the real path.

Dependencies/integration role: depends on lit, OS detection, and LLVM test config variables (`config.clang`, `config.clang_src_dir`, `config.perl_executable`, `config.have_llvm_driver`). It is the execution glue for all scan-build fixtures in this directory.

Risks/study notes: environment-sensitive; failures here can disable the whole sub-suite or point scan-build at the wrong analyzer binary. The Windows/Perl guard is explicit.
