# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-reference.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-reference.cpp`
Checks TLS reference initialization and wrapper emission across ELF/AIX versus Darwin fast TLS calling conventions. Important symbols are `thread_local int &r`, `g()`, `__tls_init`, `_ZTH1r`, and `_ZTW1r`; the main risk is wrapper linkage/calling-convention mismatch or failing to store the referenced address into the TLS slot.
