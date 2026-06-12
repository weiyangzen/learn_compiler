# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/memtag.h

## Purpose
`memtag.h` encapsulates architecture and system support for memory tagging, primarily AArch64 MTE, and provides no-return stubs when tagging is unavailable.

## Important APIs/data structures
Important APIs include `archSupportsMemoryTagging`, `archMemoryTagGranuleSize`, `untagPointer`, `extractTag`, `systemSupportsMemoryTagging`, `systemDetectsMemoryTagFaultsTestOnly`, `enableSystemMemoryTaggingTestOnly`, `ScopedDisableMemoryTagChecks`, `selectRandomTag`, `addFixedTag`, `storeTags`, `storeTag`, `loadTag`, `setRandomTag`, and `allocatorSupportsMemoryTagging<Config>`.

## Control flow
Compile-time conditions decide whether real MTE inline assembly is emitted. Runtime system support checks use auxiliary vector/prctl where available. `ScopedDisableMemoryTagChecks` saves/restores tag-check override state. Tag storage routines use MTE instructions to tag memory ranges, often zeroing while tagging.

## Dependencies
It depends on `internal_defs.h` and, when MTE can be used, system `auxv` and `prctl` headers.

## Integration points
`combined.h` uses this header for tagged allocation initialization, deallocation retagging, diagnostics, and pointer/header tag handling. `options.h` uses `allocatorSupportsMemoryTagging`.

## Risks
Unsupported paths intentionally call `UNREACHABLE`, so callers must guard with support checks. Inline assembly is architecture-sensitive. HWASan and disabled TBI configurations suppress Scudo tagging. Minimum alignment must be at least the tag granule size.

## Test/build signals
AArch64 MTE builds, fuzz builds with `SCUDO_FUZZ`, non-MTE builds, and memory-tagging allocator tests validate both real and stub paths.
