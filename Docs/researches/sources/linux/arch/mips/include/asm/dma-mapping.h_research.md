# Research: sources/linux/arch/mips/include/asm/dma-mapping.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct dma_map_ops`. Inline helpers include `get_arch_dma_ops()`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `get_arch_dma_ops()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/swiotlb.h`. Compile-time variation is controlled by `CONFIG_MACH_JAZZ`.

## Integration Points
DMA subsystem code and bus-specific drivers depend on these mappings and helper contracts.

## Risks
Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 18 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
