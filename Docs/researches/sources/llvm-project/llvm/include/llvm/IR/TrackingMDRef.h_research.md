# Research: sources/llvm-project/llvm/include/llvm/IR/TrackingMDRef.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/TrackingMDRef.h`
- RAUW-tracking smart reference for metadata. `TrackingMDRef` wraps `Metadata*` and hooks `MetadataTracking::track/untrack/retrack`; `TypedTrackingMDRef<T>` adds typed accessors; aliases `TrackingMDNodeRef` and `TrackingValueAsMetadataRef` cover common cases, and `simplify_type` specializations make these wrappers work with LLVM casting.
- Dependencies are `Metadata.h` and metadata tracking facilities; integration role is metadata-safe ownership/reference handling in passes and IR utilities when metadata nodes may be replaced. Main risks are manual typed casts in `TypedTrackingMDRef` (caller must keep type discipline) and move semantics that deliberately null out the moved-from tracked pointer.
