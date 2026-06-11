# Research: sources/llvm-project/llvm/lib/IR/DebugLoc.cpp

Source group: `group-006348-291164f5ff06`
Grouped report: `Docs/researches/groups/group-006348-291164f5ff06_research.md`

## `sources/llvm-project/llvm/lib/IR/DebugLoc.cpp`
- Purpose: implements the lightweight `DebugLoc` wrapper around `DILocation`, plus optional build-time tracking for missing-location origin/coverage.
- Important symbols:
  - Optional instrumentation under `LLVM_ENABLE_DEBUGLOC_TRACKING_ORIGIN` and `LLVM_ENABLE_DEBUGLOC_TRACKING_COVERAGE`: `DbgLocOrigin`, `DILocAndCoverageTracking`.
  - Core accessors: `get`, `getLine`, `getCol`, `getScope`, `getInlinedAt`, `getInlinedAtScope`, `getFnDebugLoc`.
  - Rewrite helpers: `replaceInlinedAtSubprogram`, `appendInlinedAt`, `getMergedLocation`, `getMergedLocations`.
  - Diagnostics: `print`, `dump`.
- Dependencies:
  - Delegates semantic work to `DILocation` and helper `getDISubprogram` from `DebugInfo.h`.
  - Optional origin tracking uses `sys::getStackTrace`.
- Integration role:
  - Serves as the instruction-facing debug location value type: passes manipulate `DebugLoc`, while actual metadata storage remains in `DILocation`.
  - Inline-chain rebuilding helpers support cloning/inlining-style transforms without directly exposing metadata surgery everywhere.
- Risks and edge cases:
  - `getFnDebugLoc` falls back to empty when the scope chain does not resolve to a `DISubprogram`.
  - `getMergedLocation` prefers non-annotated empty locations over annotated empties when coverage tracking is compiled in.
  - `setImplicitCode` mutates the underlying `DILocation`; callers need to be aware this is not a pure wrapper operation.
- Study notes:
  - `replaceInlinedAtSubprogram` and `appendInlinedAt` both use a cache to avoid rebuilding duplicate metadata chains.
  - `print` emits `file:line[:col]` plus recursive `@[ ... ]` inline context, making it a compact textual view of nested `inlinedAt` chains.
