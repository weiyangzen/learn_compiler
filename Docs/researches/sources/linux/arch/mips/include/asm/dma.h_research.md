# Research: sources/linux/arch/mips/include/asm/dma.h

## Purpose
High DMA channel support & info by Hannu Savolainen. NOTE: all this is true *only* for ISA/EISA expansions on Mips boards. It sits in performance-sensitive low-level paths where the header content directly shapes generated code.

## Important APIs/Data Structures
Inline helpers include `claim_dma_lock()`, `release_dma_lock()`, `enable_dma()`, `disable_dma()`, `clear_dma_ff()`, `set_dma_mode()`, `set_dma_page()`, `set_dma_addr()`. The macro surface is anchored by `dma_outb`, `dma_inb`, `MAX_DMA_CHANNELS`, `MAX_DMA_ADDRESS`, `MAX_DMA_PFN`, `MAX_DMA32_PFN`, `IO_DMA1_BASE`, `IO_DMA2_BASE`, `DMA1_CMD_REG`, `DMA1_STAT_REG`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `claim_dma_lock()`, `release_dma_lock()`, `enable_dma()`, `disable_dma()`, `clear_dma_ff()`, `set_dma_mode()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/io.h`, `linux/spinlock.h`, `linux/delay.h`. Compile-time variation is controlled by `CONFIG_GENERIC_ISA_DMA_SUPPORT_BROKEN`, `CONFIG_SGI_IP22`, `CONFIG_SGI_IP28`.

## Integration Points
DMA subsystem code and bus-specific drivers depend on these mappings and helper contracts.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 310 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
