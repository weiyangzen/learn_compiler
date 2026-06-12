# Research: sources/llvm-project/clang-tools-extra/test/lit.cfg.py

## Purpose
This Python file configures the `Clang Tools` lit test suite. It establishes test discovery, execution format, substitutions, feature gates, and environment isolation for clang-tools-extra tests.

## Important APIs/Data Structures
- `config.name`, `config.test_format`, `config.suffixes`, `config.excludes`, `config.test_source_root`, and `config.test_exec_root` define suite identity and roots.
- `lit.formats.ShTest` selects shell-style execution, with `LIT_USE_INTERNAL_SHELL` controlling internal versus external shell behavior.
- `llvm_config.use_clang()` installs clang substitutions and environment.
- `config.substitutions` registers `%python`, `%check_clang_tidy`, `%clang_tidy_diff`, `%run_clang_tidy`, and `%clang_tidy_headers`.
- `config.available_features` advertises optional `static-analyzer`, `custom-check`, and `plugins` features.

## Control Flow
- Import lit helpers and compute shell mode from `LIT_USE_INTERNAL_SHELL`.
- Populate suffix and exclusion lists so lit finds tests while ignoring `Inputs` fixture directories.
- Set source/execution roots, enable clang substitutions, add conditional features, and register Python-backed helper substitutions.
- Set `CLANG_NO_DEFAULT_CONFIG=1` to keep tests independent of user/system Clang config.

## Dependencies
- Python `os` and `shlex`, `lit.formats`, and `lit.llvm.llvm_config`.
- CMake-provided config attributes such as `clang_tools_binary_dir`, `python_executable`, analyzer/custom-check flags, and plugin flags.
- Helper scripts under `test/clang-tidy` and `clang-tidy/tool`.

## Integration Points
- Controls clang-tools-extra lit tests below `sources/llvm-project/clang-tools-extra/test`.
- Provides substitutions used heavily by clang-tidy infrastructure tests and tool-driver tests.
- Coordinates optional CMake features with `REQUIRES` lines in tests.

## Risks
- Changing suffixes or excludes can silently add or remove tests from the suite.
- Substitution path changes can break many tests at once.
- Shell-mode changes may expose quoting, redirection, and pipeline differences.
- Allowing default user configuration would make tests machine-dependent.

## Test/Build Signals
- File has 92 line(s).
- Healthy signal is lit discovering the expected tests and resolving `%check_clang_tidy`, `%run_clang_tidy`, and related substitutions.
- There are no local assertions; failures manifest through downstream lit tests that depend on this configuration.
