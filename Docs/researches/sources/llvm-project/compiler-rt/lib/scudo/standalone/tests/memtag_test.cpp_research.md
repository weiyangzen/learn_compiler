# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/memtag_test.cpp

## Purpose
This Linux-gated test validates Scudo's memory tagging helpers for unsupported platforms and for systems where hardware and runtime memory tag fault detection are available.

## Important APIs/Data Structures
The file tests `archSupportsMemoryTagging`, `archMemoryTagGranuleSize`, `systemDetectsMemoryTagFaultsTestOnly`, `enableSystemMemoryTaggingTestOnly`, `untagPointer`, `extractTag`, `selectRandomTag`, `addFixedTag`, `storeTag`, `loadTag`, `storeTags`, `setRandomTag`, and `ScopedDisableMemoryTagChecks`. `MemtagTest` owns a `MemMapT` mapped with `MAP_MEMTAG`.

## Control Flow
`MemtagBasicDeathTest.Unsupported` verifies that unsupported systems abort on memory-tagging APIs, skipping when HWASan is active. `MemtagTest::SetUp` skips if memory tagging or tag faults are unavailable, maps one page, and records aligned base pointers. Tests then check granule size, tag extraction, fixed tag validation, untagging, disabling tag checks, random tag distribution, masked random tags, unaligned death behavior, single-granule load/store, and range store semantics.

## Dependencies
The file includes `common.h`, `mem_map.h`, `memtag.h`, `platform.h`, and the unit test shim. It declares weak `__hwasan_init` to avoid unsupported death assertions under HWASan. Several test bodies are compiled only for `__LP64__`.

## Integration Points
Memory tagging feeds combined allocator overflow detection, secondary mappings, test main setup, and wrapper tests. This file validates the low-level tag manipulation semantics before allocator-level MTE tests use them indirectly.

## Risks
Coverage depends heavily on target architecture, kernel support, and runtime fault detection. Random tag checks use a loose distribution threshold and are not PRNG quality tests. Death checks are disabled or skipped in non-debug or unsupported configurations.

## Test/Build Signals
On unsupported Linux systems, expected death behavior is the signal. On supported tagging systems, passing tests confirm tag granule alignment, tag propagation, tag fault suppression, and store/load correctness.
