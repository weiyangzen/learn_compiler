# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-p2m.c

## Purpose
This file manages the SOLO6x10 PCI-to-memory P2M DMA engines. It provides synchronous DMA helpers for direct and descriptor-based transfers, handles P2M interrupts and PCI P2M errors, and probes external SDRAM size by writing and reading test patterns.

## Important APIs and Data Structures
`solo_p2m_dma()` maps a CPU buffer for DMA, calls `solo_p2m_dma_t()`, and unmaps it. `solo_p2m_dma_t()` builds a single transfer descriptor and calls `solo_p2m_dma_desc()`.

`solo_p2m_fill_desc()` fills `struct solo_p2m_desc` fields for read or write, copy size, burst size, repeat count, external increment, PCI increment, DMA address, and external address.

`solo_p2m_dma_desc()` is the central transfer executor. It selects P2M engine 0 unless `multi_p2m` is enabled on non-6110 devices, locks the selected `struct solo_p2m_dev`, starts either hardware descriptor mode or manual descriptor stepping, waits for completion, and returns `-EIO`, `-EAGAIN`, or success.

Module parameters `multi_p2m` and `desc_mode` enable multi-engine and descriptor-mode behavior for 6010-era hardware.

## Control Flow
Initialization sets up all four P2M engines, initializes mutexes/completions, programs `SOLO_P2M_CONFIG()`, and enables each P2M IRQ. It then tries SDRAM sizes from larger to smaller by programming `SOLO_DMA_CTRL`, resetting the chip, and running `solo_p2m_test()` at high addresses.

For manual descriptor stepping, `solo_p2m_dma_desc()` stores the descriptor array and starts `desc[1]`; `solo_p2m_isr()` completes the request when `desc_idx` has reached `desc_count`, otherwise it programs the next descriptor and restarts the engine. For hardware descriptor mode, it writes the descriptor DMA address and count and waits for the hardware to interrupt.

`solo_p2m_error_isr()` reads `SOLO_PCI_ERR`, checks P2M error bits, marks every P2M engine as failed, stops each engine, and completes waiters.

## Dependencies
The file depends on DMA mapping APIs, coherent external SDRAM layout macros, P2M register definitions, completions, mutexes, atomic engine selection, and the device IRQ dispatch path.

## Integration Points
Display capture, audio capture, encoder extraction, OSD, motion, and SDRAM probing all use P2M helpers. `solo_p2m_isr()` and `solo_p2m_error_isr()` are declared in `solo6x10.h` for the core interrupt handler. `SOLO_SDRAM_END()` from the layout header is checked after probing to ensure all reserved regions fit.

## Risks
Descriptor arrays intentionally use `desc[1]` as the first real descriptor, so callers must allocate and count with that convention. Timeout returns are `-EAGAIN`, and the hardware control register is cleared after wait; repeated timeouts may leave upper layers with dropped frames. Descriptor mode and multi-engine mode are disabled by default and called out as 6010-only, reflecting hardware-specific risk. `solo_p2m_test()` only tests selected high addresses, not every reserved region.

## Test and Build Signals
Build coverage requires DMA, PCI, and SOLO register definitions. Runtime signals include detected `solo_dev->sdram_size`, no SDRAM size error, P2M IRQ completions, zero P2M timeout growth during normal capture, and successful video/audio/encoder transfers. Module parameter combinations should be tested separately on 6010 hardware and avoided on 6110 paths as the code does.
