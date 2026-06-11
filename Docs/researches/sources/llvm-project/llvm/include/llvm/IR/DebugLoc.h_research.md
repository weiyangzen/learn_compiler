# Research: sources/llvm-project/llvm/include/llvm/IR/DebugLoc.h

Source group: `group-006200-1aa132d5d6f9`
Grouped report: `Docs/researches/groups/group-006200-1aa132d5d6f9_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DebugLoc.h`
Purpose: `DebugLoc` is a lightweight, tracking wrapper around `DILocation` for use on instructions and APIs that should not depend directly on full debug metadata internals.

Important symbols/configuration:
- `DebugLoc` exposes pointer-like access to `DILocation` while remaining nullable and cheap to copy.
- In coverage-tracking builds, `DebugLocTrackingRef` becomes `DILocAndCoverageTracking` instead of plain `TrackingMDNodeRef`.
- `DebugLocKind` annotates intentionally-empty locations: `Normal`, `CompilerGenerated`, `Dropped`, `Unknown`, `Temporary`.
- Optional origin tracking (`LLVM_ENABLE_DEBUGLOC_TRACKING_ORIGIN`) records stack traces in `DbgLocOrigin` for diagnosing where empty/unexpected locations came from.
- Core helpers:
  - `getMergedLocation` / `getMergedLocations`
  - `orElse`
  - `appendInlinedAt`
  - `replaceInlinedAtSubprogram`
  - `getFnDebugLoc`
  - `isSameSourceLocation`

Dependencies:
- `TrackingMDRef.h` provides RAUW-safe metadata tracking.
- Forward declarations keep this header light; it depends on `DILocation` behavior without pulling in `DebugInfoMetadata.h`.

Integration role:
- This is the instruction-facing debug location API. Passes and IR builders can attach, merge, preserve, or intentionally drop locations without manipulating `DILocation` storage directly.
- The conditional coverage/origin machinery makes the same API serve both production builds and debugify-style diagnostics.

Risks:
- Constructing from arbitrary `MDNode*` is allowed for textual IR forward references, but later access assumes it resolves to `DILocation`.
- Semantics differ by build configuration: annotated empty locations exist only when tracking coverage is enabled.
- `orElse` is not a trivial null-coalescing helper in coverage builds; it preserves annotation semantics.

Study notes:
- Treat `DebugLoc` as the public instruction API and `DILocation` as the metadata implementation detail.
- If researching location propagation bugs, focus on merge behavior, inline-chain rebuilding, and the annotated-empty-location states.
