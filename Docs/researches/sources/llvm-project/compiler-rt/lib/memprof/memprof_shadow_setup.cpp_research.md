# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_shadow_setup.cpp

## Purpose
Maps and protects MemProf shadow memory. It reserves the shadow ranges used by `memprof_mapping.h` and optionally protects the gap between low and high shadow regions.

## Important APIs/Data Structures
Important APIs include `ProtectGap` and `InitializeShadowMemory`. They operate on `kLowShadowBeg`, `kLowShadowEnd`, `kHighShadowBeg`, `kHighShadowEnd`, `kShadowGapBeg`, and `kShadowGapEnd`.

## Control Flow
The flow reserves low and high shadow memory ranges based on the dynamic shadow address. If `protect_shadow_gap` is enabled, it protects the gap, taking special care around zero-based shadow addresses and page alignment.

## Dependencies
Depends on MemProf mapping constants, internal flags, and sanitizer_common memory mapping helpers such as `ReserveShadowMemoryRange` and `ProtectGap`.

## Integration Points
Integrates with `memprof_rtl.cpp` initialization before allocator use and with instrumentation callbacks that assume shadow addresses are mapped and gap accesses fail predictably.

## Risks
Risks include address-space collisions, incorrect gap protection in zero-based shadow mode, and mapping failures on unusual virtual address layouts. Protection policy is controlled by a runtime flag.

## Test/Build Signals
Build signals include successful `InitializeShadowMemory` during runtime startup. Tests should validate address-space layout printing, protected gap faults or accessibility, and allocations near low/high mapping boundaries.

