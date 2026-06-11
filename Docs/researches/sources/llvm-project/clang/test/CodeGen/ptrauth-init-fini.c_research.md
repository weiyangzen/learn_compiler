# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-init-fini.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-init-fini.c`
Purpose: tests whether constructors/destructors in `llvm.global_ctors` / `llvm.global_dtors` are emitted as signed or plain pointers depending on `-fptrauth-init-fini` and address-discrimination mode. Important symbols are global `x`, constructor `foo`, destructor `bar`, and `main`; dependencies are AArch64 ELF with `+pauth`. Integration role: validates module-level init/fini table signing policy; risk is low but ABI/security relevant.
