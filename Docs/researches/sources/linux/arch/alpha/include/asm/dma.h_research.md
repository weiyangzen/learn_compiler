# Research: sources/linux/arch/alpha/include/asm/dma.h

## Purpose
`dma.h` implements Alpha’s ISA-DMA control interface, closely mirroring classic i386 8237 DMA programming while adding Alpha-specific address-limit constants and high-page support.

## Important APIs/data structures
- Hardware constants for DMA controller ports, page/hipage registers, modes, and channel counts.
- Architecture DMA address limits: `MAX_ISA_DMA_ADDRESS`, `MAX_DMA_ADDRESS`, plus platform-specific maxima for Ruffian, Sable, and Alcor.
- Locking API: `dma_spin_lock`, `claim_dma_lock()`, `release_dma_lock()`.
- Channel control helpers: `enable_dma`, `disable_dma`, `clear_dma_ff`, `set_dma_mode`, `set_dma_ext_mode`, `set_dma_page`, `set_dma_addr`, `set_dma_count`, `get_dma_residue`.
- Allocation hooks: `request_dma`, `free_dma`, `check_dma`.

## Control flow
The inline helpers branch on whether the channel is in controller 1 (`0..3`) or controller 2 (`5..7`) and program the appropriate ports. `set_dma_page()` writes page and hipage registers, masking the low bit for word-mode channels. `set_dma_addr()` writes low/mid address bytes then writes the high page last to enable 32-bit mode. `get_dma_residue()` reads the count register twice and reconstructs the remaining byte count.

## Dependencies
- `linux/spinlock.h` and `asm/io.h` for locking and port I/O.
- Kernel DMA core for the allocation functions.
- Machine-vector configuration for platform-specific address limits.

## Integration points
- Used by legacy ISA DMA clients such as the floppy layer.
- Relies on Alpha I/O port primitives and platform-specific direct-map assumptions.

## Risks
- ISA DMA hardware has strict low-memory, boundary, and alignment constraints; callers must satisfy them manually.
- The helpers assume the flip-flop state is managed correctly, often with interrupts disabled.
- Channel 4 and word-mode channels have legacy quirks that are easy to misuse.

## Test/build signals
- Build signal is successful compilation of legacy DMA users.
- Runtime signals include correct DMA transfers for ISA-compatible devices and sane residue/count behavior.
