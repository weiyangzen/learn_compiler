# Research: sources/llvm-project/llvm/include/llvm/CAS/OnDiskDataAllocator.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/OnDiskDataAllocator.h`
- Purpose: file-backed variable-size data allocator with 8-byte alignment and optional user header metadata.
- Important symbols: `OnDiskDataAllocator::allocate`, `get`, `getUserHeader`, `size`, `capacity`, `create`; `OnDiskPtr` wraps `FileOffset` plus mutable view to allocated bytes.
- Dependencies/integration: sits under on-disk CAS storage, using `FileOffset`, `ArrayRef`, and optional `OnDiskCASLogger`; implemented behind `ImplType` pimpl.
- Risks/study notes: allocator does not track record lengths, so callers must know sizes externally; comments note 0-padding without guaranteed NUL termination; move-only semantics suggest live mapped resources underneath.
