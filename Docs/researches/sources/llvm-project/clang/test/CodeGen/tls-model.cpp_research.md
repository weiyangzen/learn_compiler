# Research: sources/llvm-project/clang/test/CodeGen/tls-model.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/tls-model.cpp`
Purpose: validates default and explicit TLS model lowering, plus C++ TLS objects and guard emission. Symbols `x`, `_ZZ1fvE1y`, `z`, `s1`, `t1`, and `__tls_guard` are checked across GD/LD/IE/LE modes; the fragile area is propagation of global `-ftls-model` versus per-variable overrides.
