# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_is_lock_free.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_is_lock_free.c`
Purpose: Tests folding and builtin lowering for `__atomic_is_lock_free`, `__atomic_always_lock_free`, and C11 lock-free queries on SystemZ. Important symbols are aligned and unaligned 128-bit globals, `AtomicStruct`, and `Atomic_fp128`; key checks distinguish compile-time `true/false` from library calls. Integration role is front-end knowledge of target lock-free capabilities plus correct alignment-sensitive decisions. Risk/study note: this is highly ABI/target-feature specific and valuable when atomic lowering changes.
