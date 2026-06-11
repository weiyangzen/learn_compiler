# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-assign-volatile-synthesis.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-volatile-synthesis.cpp`
Verifies assignment of a volatile-containing union/bitfield wrapper lowers to `llvm.memcpy` rather than fieldwise stores. Key types are `ioapic_redir_t` and `ioapic_shadow_struct`; the risk is violating volatile or layout expectations by decomposing the assignment.
