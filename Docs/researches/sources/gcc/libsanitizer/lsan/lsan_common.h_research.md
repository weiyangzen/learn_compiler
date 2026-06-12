# Research: sources/gcc/libsanitizer/lsan/lsan_common.h

## Purpose
This private header defines the common LeakSanitizer contract. It centralizes platform enablement rules, chunk tagging, leak-report structures, allocator/thread hooks, scanning helpers, and the public weak hook declarations that surrounding runtimes rely on.

## Important APIs/data structures
- `CAN_SANITIZE_LEAKS` encodes the architecture/OS support matrix.
- `ChunkTag` distinguishes directly leaked, indirectly leaked, reachable, and ignored chunks.
- `LsanMetadata` abstracts chunk allocation/tag/stack metadata access.
- `Flags`, `LeakedChunk`, `Leak`, `LeakedObject`, and `LeakReport` define the reporting model.
- `ScopedStopTheWorldLock`, `CheckForLeaksParam`, and `Frontier` define the stop-the-world scanning interface.

## Control flow
The header mostly declares interfaces, but it defines a few important inline behaviors: `ScopedStopTheWorldLock` locks thread and allocator state in constructor/destructor order, `Flags::pointer_alignment()` derives scan alignment from `use_unaligned`, and `IsSpecialCaseOfOperatorNew0()` hides ABI-specific array-cookie quirks for zero-length `new[]` allocations.

## Dependencies
It includes allocator, common runtime, range, stack depot, stop-the-world, symbolizer, and thread-registry headers from `sanitizer_common`. It also forward-declares sanitizer thread and TLS types that platform implementations fill in.

## Integration points
This header is the seam between the common leak engine and platform/tool-specific implementations. Parent tools must provide thread access, allocator locking, chunk iteration, global scanning, and stop-the-world callbacks consistent with these declarations, and external code can call `__lsan_register_root_region` and `__lsan_unregister_root_region` through the declared C ABI.

## Risks
The support matrix is easy to misread because it mixes OS, word size, and architecture exceptions. The ABI cookie helpers are intentionally narrow and can become stale if a platform’s C++ ABI behavior changes. The contract also assumes embedders obey lock-order and metadata semantics exactly, or leak classification will become inconsistent.

## Test/build signals
This file is pure interface surface, but it drives whether the implementation compiles real logic or stubs. The weak hook declarations and `lsan_flags.inc` inclusion show that build-time success alone is not enough; runtime configuration and linker-provided weak symbols materially affect behavior.
