# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coro-dwarf-key-instrs.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coro-dwarf-key-instrs.cpp`
Purpose: ensures coroutine functions do not advertise `keyInstructions: true`, as coroutine instrumentation is not yet supported. Important symbols are coroutine `f_coro`, promise scaffolding, and move/copy-only types. Integration is an explicit exclusion in debug-info emission for coroutines; risk is future coroutine support changing this contract.
