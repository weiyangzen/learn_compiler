# Research: sources/llvm-project/llvm/include/llvm/IR/ValueMap.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ValueMap.h`
- Purpose: provides `ValueMap<KeyT, ValueT, Config>`, a DenseMap-like container whose `Value*` keys stay safe across RAUW/deletion.
- Important symbols: `ValueMapConfig` customization points (`FollowRAUW`, `onRAUW`, `onDelete`, `getMutex`, `ExtraData`); `ValueMapCallbackVH` key wrapper; optional metadata map `MDMap`; `AtomMap` for `(InlinedAt, old atom)` remapping; iterator proxy `ValueMapIteratorImpl`.
- Dependencies/integration: uses `CallbackVH` to receive lifecycle events from `Value`; default behavior is to erase on delete and migrate mappings on RAUW; optional mutex hooks support external synchronization.
- Risks/study notes: copy/move of `ValueMap` is disabled because callbacks store the owning map pointer; RAUW callbacks can destroy the callback object mid-handler, so code carefully copies `*this`; if `FollowRAUW` is disabled, stale-key behavior becomes the caller’s responsibility.
