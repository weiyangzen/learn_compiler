# Research: sources/llvm-project/clang/test/OpenMP/debug_private.c

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug_private.c`
Purpose: debug-info regression for `private`, `firstprivate`, and task-related variables. Important symbols are recursive `foo(int n)`, locals `res`, `priv1`, `priv2`, `fpriv`, and the task region that uses `shared(res) private(priv1, priv2) firstprivate(fpriv)`. Dependencies are OpenMP task outlining, debug info kinds (`constructor`, `limited` versus negative checks for line-only modes), and `printf` use to keep values live. Integration role: checks that private and firstprivate task variables get `#dbg_declare` with dereference expressions in rich debug modes, while low-detail debug modes omit them. Study note: this is a useful reference for how Clang debugs task private storage rather than loop/parallel private storage.
