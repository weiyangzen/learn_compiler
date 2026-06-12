# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/common.h

## Purpose
This header defines the shared wire-format state between the GWP-ASan allocator, in-process crash handler, and out-of-process crash dump consumers. It is the central metadata contract for diagnosing sampled heap errors.

## Important APIs/Data Structures
Important definitions include `AllocatorVersionMagic`, `Error`, `AllocationMetadata`, nested `CallSiteInfo`, and `AllocatorState`. It declares `ErrorToString`, `getThreadID`, metadata recording methods, pointer/slot helpers, and architecture-specific static layout assertions.

## Control Flow
Consumers use `AllocatorState::pointerIsMine()` for pool membership, `slotToAddr()` and `getNearestSlot()` for attribution, `isGuardPage()` for overflow/underflow classification, and `internallyDetectedErrorFaultAddress()` for allocator-raised invalid/double-free faults. Metadata recording methods are implemented in `common.cpp`.

## Dependencies
It depends on `definitions.h`, `options.h`, `<stddef.h>`, and `<stdint.h>`. Platform-specific `common_*.cpp` files provide `getThreadID()`.

## Integration Points
`guarded_pool_allocator.*` owns and mutates `AllocatorState` and `AllocationMetadata`; `crash_handler.*` reads them through the C API; minidump/offline tooling relies on the layout magic and versioning.

## Risks
This header is ABI-like for crash reports. Reordering fields or changing sizes without updating `AllocatorVersionMagic::kAllocatorVersion` and static asserts can break external symbolizers or crashpad consumers. `pointerIsMine()` checks only pool bounds, not liveness.

## Test/Build Signals
Compile-time static assertions validate known layouts on supported architectures. Runtime validation comes from crash-handler API, allocator, backtrace, and recoverable-mode tests.
