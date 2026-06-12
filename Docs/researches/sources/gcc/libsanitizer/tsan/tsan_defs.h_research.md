# Research: sources/gcc/libsanitizer/tsan/tsan_defs.h

## Purpose
Defines core TSan constants, primitive types, feature toggles, forward declarations, helper templates, and central runtime metadata structures used across the race detector.

## Important APIs/Data Structures
- Execution/history constants: `kThreadSlotCount`, `kEpochBits`, `kShadowCnt`, `kShadowCell`, `kMetaShadowCell`, `kCompressedAddrBits`, `kCollectHistory`.
- Types and helpers: `Sid`, `Epoch`, `EpochInc`, `EpochOverflow`, `min`, `max`, `RoundUp`, `RoundDown`, `GetLsb`.
- Data structures: `MD5Hash`, `MBlock`.
- Access classification flags in `enum : AccessType`.
- External tagging enum `ExternalTag`.
- Build-consistency hooks `build_consistency_*()` and `build_consistency()`.

## Control Flow
Most content is declarative. Runtime code uses these definitions to interpret shadow cells, allocator metadata, thread epochs, and access semantics. `build_consistency()` is a lightweight link-time/runtime guard ensuring all translation units were compiled with matching debug/release settings.

## Dependencies
Depends on sanitizer internal definitions, libc and mutex wrappers, optional SSE headers when vectorization is enabled, and UBSan platform declarations.

## Integration Points
This is one of TSan’s foundational headers: allocator code, shadow-memory logic, report generation, synchronization tracking, and interceptors all depend on the constants and structs defined here.

## Risks
These values encode deep assumptions about shadow-memory packing, compressed address width, and metadata bit fields; changing them requires coordinated updates across the whole runtime. The file also uses nonstandard tricks to include SIMD intrinsics without pulling prohibited standard headers.

## Test/Build Signals
Every TSan object includes or depends on this header, so compile breaks are immediate if it drifts. Behavioral signals come from global TSan correctness: shadow mapping, metadata packing, history tracking, and build-consistency checks.
