# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-callback.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-callback.c`
Purpose: distinguishes declared-vs-defined callback functions when their addresses are used, on BPF. Important symbols are `do_work1` (declare only), `do_work2` (later defined), `bpf_helper1`, and `prog*` functions. Integration is attaching `!dbg` to declarations used as function pointers; risk is declaration/definition coalescing regressions.
