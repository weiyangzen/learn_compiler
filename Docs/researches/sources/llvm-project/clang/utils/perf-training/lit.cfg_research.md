# Research: sources/llvm-project/clang/utils/perf-training/lit.cfg

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/perf-training/lit.cfg`
Main lit config for instrumented PGO perf training. Important logic computes Darwin sysroot flags, chooses the Clang path, optionally excludes `llvm-support` when not using the LLVM build, defines a `cc1` wrapper via `perf-helper.py`, and sets `%clang*` substitutions plus `LLVM_PROFILE_FILE`; integration is the test harness for generating profraw training data. Risks are platform dependence, environment sensitivity, and string-based command assembly.
