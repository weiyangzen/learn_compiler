# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-thread-local-constinit.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-thread-local-constinit.cpp`
Purpose: validates TLS definitions, wrappers, and initialization behavior for `thread_local constinit` across Linux and Darwin. Important symbols are `a`..`f`, `e2`, `nd`, `get_*` accessors, `__tls_init`, and wrapper symbols like `_ZTW1a`; checks distinguish when a wrapper call is mandatory versus direct `llvm.threadlocal.address`, and when TLS dtors/atexit are registered. Study note: this is a key test for platform-specific TLS ABI and the effect of `constinit` on speculative wrapper emission.
