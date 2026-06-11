# Research: sources/llvm-project/clang/utils/perf-training/order-files.lit.cfg

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/perf-training/order-files.lit.cfg`
Lit config for DTrace-based order-file collection. It computes Darwin sysroot flags, constructs `dtrace` and `dtrace --cc1` wrappers through `perf-helper.py`, optionally adds `--use-oneshot` on Darwin, and exposes `%clang*` substitutions; integration is profiling Clang execution order for later symbol ordering. The main risk is tight coupling to DTrace availability and platform behavior.
