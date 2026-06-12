# Research: sources/llvm-project/compiler-rt/lib/asan/asan_shadow_setup.cpp

## Purpose
Sets up ASan shadow memory for non-Fuchsia platforms, including dynamic shadow selection, shadow range reservation, and shadow gap protection.

## Important APIs/Data Structures
The key exported implementation function is `InitializeShadowMemory`. Helpers include `ProtectGap` and `MaybeReportLinuxPIEBug`. It updates the global interface symbol `__asan_shadow_memory_dynamic_address`.

## Control Flow
Initialization starts with an uninitialized sentinel. If the low shadow address indicates dynamic mapping, it finds a dynamic shadow start and records it. It checks whether the full shadow range is available; on Linux x86_64 it may set mid-memory ranges if full shadow is unavailable. It then reserves low/mid/high shadow ranges and protects shadow gaps, or tries to re-exec without ASLR before reporting an unrecoverable layout conflict.

## Dependencies
Uses `asan_internal.h`, `asan_mapping.h`, sanitizer memory mapping/protection helpers, and platform macros.

## Integration Points
Called from `asan_rtl.cpp` during runtime initialization before allocator use. Platform files supply `FindDynamicShadowStart`, `TryReExecWithoutASLR`, and related mapping checks.

## Risks
Address-space layout assumptions are architecture and kernel dependent. Shadow overlap with existing mappings is fatal. Disabling `protect_shadow_gap` requires mapping shadow for the gap itself.

## Test/Build Signals
Tests should cover fixed and dynamic shadow mapping, unavailable full shadow with mid-memory fallback, `protect_shadow_gap=0`, and diagnostic output for mapping conflicts.
