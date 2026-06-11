# Research: sources/llvm-project/llvm/include/llvm/ADT/IntrusiveRefCntPtr.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/IntrusiveRefCntPtr.h`
- Purpose: intrusive shared-ownership pointer; pointee owns its own refcount via `RefCountedBase`, `ThreadSafeRefCountedBase`, custom `Retain`/`Release`, or `IntrusiveRefCntPtrInfo`.
- Key pieces: `RefCountedBase` uses plain `unsigned`; `ThreadSafeRefCountedBase` uses `std::atomic<int>` with relaxed increments and acq_rel decrements; `IntrusiveRefCntPtr` retains on construction/copy, transfers on move, supports converting ctors, `reset()`, `resetWithoutRelease()`, `useCount()`, and `makeIntrusiveRefCnt`.
- Dependencies / role / risks: depends only on standard atomics/memory and hooks into LLVM casting through `simplify_type`; used anywhere LLVM wants reference-counted nodes without external control blocks. Risks: not cycle-breaking, raw-pointer ctor assumes the pointee starts with refcount 0, `resetWithoutRelease()` is an intentional escape hatch that can leak or transfer ownership incorrectly, and thread safety exists only when the pointee’s base/traits are thread-safe.
