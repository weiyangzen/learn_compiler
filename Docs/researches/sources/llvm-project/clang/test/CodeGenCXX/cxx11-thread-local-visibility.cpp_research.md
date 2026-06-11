# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-visibility.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-visibility.cpp`
Visibility regression for TLS variables and their wrappers, contrasting ELF/AIX hidden/default visibility with Darwin internalized TLS storage and fast wrappers. Key globals are `default_tls` and `hidden_tls`; the risk is linker-visible wrapper visibility drifting from variable visibility.
