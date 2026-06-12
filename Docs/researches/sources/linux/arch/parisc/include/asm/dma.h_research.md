# Research: sources/linux/arch/parisc/include/asm/dma.h

## Purpose
Architecture header that defines PARISC architecture-specific constants, declarations, inline helpers, and ABI-visible layouts.

## Important APIs/Data Structures
Defined inline/local routines: `claim_dma_lock`, `release_dma_lock`, `get_dma_residue`, `enable_dma`, `disable_dma`, `clear_dma_ff`, `set_dma_mode`, `set_dma_page`, `set_dma_addr`, `set_dma_count`. Important macros/constants: `dma_outb`, `dma_inb`, `DMA_CHUNK_SIZE`, `MAX_DMA_ADDRESS`, `MAX_DMA_CHANNELS`, `DMA_MODE_READ`, `DMA_MODE_WRITE`, `DMA_MODE_CASCADE`, `DMA_AUTOINIT`, `IO_DMA1_BASE`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_SUPERIO`.

## Dependencies
Direct include dependencies: `asm/io.h`. Behavior/layout depends on config guards such as `CONFIG_SUPERIO`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_SUPERIO` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
