# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-wasm.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-wasm.cpp`
Covers WebAssembly-specific static initialization rules: tentative definitions must not become common blocks, guarded local statics use ARM-style low-bit tests when atomics and bulk memory are available, and fallback code paths avoid `__cxa_guard_acquire` without those features. It also checks normal global constructor emission for `A theA`. High-risk integration points are target-feature-conditioned guard ABI and address/alignment differences between wasm32 and wasm64.
