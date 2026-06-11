# Research: sources/llvm-project/clang/utils/perf-training/bolt.lit.cfg

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/perf-training/bolt.lit.cfg`
Lit configuration for BOLT profile-generation runs. It selects a wrapper mode based on `config.clang_bolt_mode`, builds `%clang*` substitutions and CMake compiler args, and wires tests to `perf-helper.py perf` when using perf/LBR modes; integration is the test harness layer above perf/BOLT training. Main risk is mode-specific command-string assembly and reliance on environment/config values supplied by the site config.
