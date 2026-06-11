# Research: sources/llvm-project/llvm/include/llvm/IR/ValueHandle.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ValueHandle.h`
- Purpose: defines smart-handle types that observe `Value` deletion and RAUW.
- Important symbols: `ValueHandleBase` with kind tag `Assert/Callback/Weak/WeakTracking`, intrusive handle list links, and callbacks `ValueIsDeleted`/`ValueIsRAUWd`; handle flavors `WeakVH`, `WeakTrackingVH`, `AssertingVH<T>`, `TrackingVH<T>`, `CallbackVH`, `PoisoningVH<T>`.
- Dependencies/integration: built directly on `Value` lifecycle hooks; DenseMap support is provided for several handle types, allowing them to serve as keys without raw dangling-pointer hazards.
- Risks/study notes: semantics differ sharply by handle kind: `WeakVH` nulls on delete, `WeakTrackingVH` follows RAUW, `AssertingVH` catches delete misuse, `TrackingVH` enforces type on dereference, `PoisoningVH` preserves raw identity but traps later use; ABI-breaking-check builds materially change behavior.
