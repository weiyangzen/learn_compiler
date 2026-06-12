# Research: sources/linux/arch/mips/include/asm/mach-lantiq/xway/xway_dma.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct ltq_dma_desc`, `struct ltq_dma_channel`, `struct device`.
Declared or inline entry points: `ltq_dma_enable_irq()`, `ltq_dma_disable_irq()`, `ltq_dma_ack_irq()`, `ltq_dma_open()`, `ltq_dma_close()`, `ltq_dma_alloc_tx()`, `ltq_dma_alloc_rx()`, `ltq_dma_free()`, `ltq_dma_init_port()`.
Representative macros/constants: `LTQ_DMA_H__`, `LTQ_DESC_SIZE`, `LTQ_DESC_NUM`, `LTQ_DMA_OWN`, `LTQ_DMA_C`, `LTQ_DMA_SOP`, `LTQ_DMA_EOP`, `LTQ_DMA_TX_OFFSET`, `LTQ_DMA_RX_OFFSET`, `LTQ_DMA_SIZE_MASK`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.
The descriptor lifecycle is explicit: software allocates descriptor rings, opens a channel, hands ownership to hardware with control bits, acknowledges interrupts, and frees resources during shutdown.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
