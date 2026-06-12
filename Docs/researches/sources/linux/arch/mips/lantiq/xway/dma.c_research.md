# Research: sources/linux/arch/mips/lantiq/xway/dma.c

## Purpose
- Implements the XWAY DMA engine support layer, including channel allocation, descriptor setup, IRQ masking/acking, port burst programming, and early platform-driver initialization.

## Important APIs/Data Structures
- Exported helpers include `ltq_dma_enable_irq()`, `ltq_dma_disable_irq()`, `ltq_dma_ack_irq()`, `ltq_dma_open()`, `ltq_dma_close()`, `ltq_dma_alloc_tx()`, `ltq_dma_alloc_rx()`, `ltq_dma_free()`, `ltq_dma_init_port()`, and related descriptor/channel setup routines.
- Global state is held in `ltq_dma_membase` and protected by `ltq_dma_lock`.
- The platform probe is `ltq_dma_init()`, registered through `postcore_initcall(dma_init)`.

## Control Flow
- Per-channel operations first select the active channel via `LTQ_DMA_CS`, then mutate control or interrupt registers under a spinlock.
- Descriptor-allocation paths reserve coherent descriptor rings, program base/length registers, and reset channels before enabling RX or TX-specific behavior.
- Port initialization adjusts packet-drop, endianness, and TX/RX burst settings based on the caller's requested port profile.
- Platform probe maps registers, enables the DMA clock, resets the engine, disables global interrupts, discovers the number of hardware channels from `LTQ_DMA_ID`, and resets/configures each channel for polling mode.

## Dependencies
- Depends on `xway_dma.h` structures and constants, generic DMA-coherent allocation, the local clock layer, and a DT node compatible with `lantiq,dma-xway`.
- Uses hard MMIO programming rather than DMAEngine framework abstractions.

## Integration Points
- This is the low-level DMA provider consumed by XWAY Ethernet and other SoC-local peripherals that understand the `ltq_dma_channel` API.
- Its early `postcore_initcall` timing ensures DMA infrastructure is ready before many device drivers probe.

## Risks
- Descriptor-ring or channel-reset mistakes can corrupt memory, lose packets, or wedge the DMA core in ways that affect multiple peripherals.
- The probe path `panic()`s on missing resources or clocks, reflecting that DMA is considered foundational on these systems.

## Test/Build Signals
- A successful probe logs hardware revision, port count, and channel count.
- Functional signals include correct interrupt behavior, descriptor ownership, and stable DMA-backed peripheral traffic.
