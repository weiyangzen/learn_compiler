# Research: sources/llvm-project/clang/test/OpenMP/spirv_variant_match.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/spirv_variant_match.cpp`
Device-variant selection test for `declare variant` on SPIR-V targets. Symbols are the base `foo()`, multiple conditional `begin declare variant match(...)` forms, and a `target map(from: res)` call site; checks verify that an `$ompvariant$` device symbol is emitted and actually called from target code. Dependencies are `declare target`, variant matching on `device` vs `target_device`, `arch(spirv64)` and `kind(gpu)`, and host/device offload compilation. Risks are matcher normalization bugs or wrong variant selection on SPIR-V; study the macro-controlled matrix as targeted coverage for equivalent selector spellings.
