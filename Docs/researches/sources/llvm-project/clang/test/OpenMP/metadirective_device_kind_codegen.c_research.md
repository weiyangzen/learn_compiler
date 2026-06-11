# Research: sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.c

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.c`
- Purpose: C codegen test for `device={kind(...)}` trait selection across host-only triples.
- Important symbols/config: `foo` contains `kind(any)`, `kind(host,cpu)`, `kind(nohost,gpu)`, and `kind(gpu)` with `default(parallel for)`. `FileCheck` verifies all host-side choices lower to `parallel` / `parallel for` runtime calls and outlined functions.
- Dependencies/integration/risk: depends on host triple classification and metadirective device-kind resolution. Useful baseline for semantic trait matching in C mode; future `kind` semantics changes will ripple here.
