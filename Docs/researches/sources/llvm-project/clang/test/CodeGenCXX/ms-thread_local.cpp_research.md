# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-thread_local.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thread_local.cpp`
Purpose: verifies MSVC-style thread-local initialization, guards, linker options, and compatibility-version differences. Key symbols are templated `thread_local A a<T>`, `b`, references `c/d`, `e`, helper `__tls_init`, and `__dyn_tls_on_demand_init`; flags `-fno-ms-tls-guards` and `-ftls-model=local-dynamic` alter expectations. Dependencies/integration: Win32 TLS runtime protocol and compatibility version gating. Risks/study notes: the guard variable and on-demand init call are the key moving parts.
