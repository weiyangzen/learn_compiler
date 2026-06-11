# Research: sources/llvm-project/clang/test/Modules/explicit-build-flags.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-flags.cpp`
Purpose: tests that explicitly loaded modules remain usable across many option changes (`-D`, `-W`, `-I`, PIC/PIE, static, sanitize, optimization) and that macro leakage behaves correctly. Role: configuration-mismatch policy regression for explicit PCMs. Risk: intentionally shows explicit modules ignore many context changes that would rebuild implicit modules.
