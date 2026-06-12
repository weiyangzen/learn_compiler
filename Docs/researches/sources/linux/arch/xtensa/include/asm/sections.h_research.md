# Research: sources/linux/arch/xtensa/include/asm/sections.h

## Purpose
- Declares linker symbols for special Xtensa text regions such as exception vectors, secondary reset code, and optional XIP ranges.

## Important APIs/Data Structures
- Start/end symbol pairs for window, debug, kernel, user, double-exception, interrupt-level, and XIP text sections.

## Control Flow
- Compile-time config gates which symbol families exist, letting code reference only the vector sections that are actually linked.

## Dependencies
- Depends on `asm-generic/sections.h` plus kernel config choices like `CONFIG_VECTORS_ADDR`, `CONFIG_SECONDARY_RESET_VECTOR`, and `CONFIG_XIP_KERNEL`.

## Integration Points
- Used by low-level cache, boot, or image-management code that needs exact bounds for vector text or XIP regions.
- Referenced by process or hibernation code via the generic linker-section symbols.

## Risks
- These declarations must stay aligned with linker-script output; stale names produce link failures or, worse, wrong section-boundary assumptions.

## Test/Build Signals
- Build signal is successful linkage of vector and XIP-aware code paths.
- Runtime signals include correct section-boundary use when flushing caches or preserving non-save regions.
