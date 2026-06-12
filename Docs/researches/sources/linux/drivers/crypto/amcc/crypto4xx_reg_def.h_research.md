# Research: sources/linux/drivers/crypto/amcc/crypto4xx_reg_def.h

## Purpose
Provides the PPC4xx accelerator register map, interrupt constants, descriptor/ring bitfield layouts, and the packed hardware descriptor structures used by the core driver.

## Important APIs/Data Structures
- Register offsets for the packet engine, rings, interrupts, device control, and PRNG blocks.
- Initialization constants such as `PPC4XX_BYTE_ORDER`, `PPC4XX_PD_DONE_INT`, ring sizes, thresholds, and TRNG enable bit.
- Packed ring structures: `struct ce_gd`, `struct ce_sd`, and `struct ce_pd`.
- Bitfield unions: `ce_pe_dma_cfg`, `ce_ring_size`, `ce_ring_control`, `ce_io_threshold`, `ce_pd_ctl`, and `ce_pd_ctl_len`.

## Control Flow
The header itself is declarative, but it defines the shape of almost every MMIO transaction in `crypto4xx_core.c`: hardware init writes these register offsets and bitfields, request submission fills `struct ce_pd`, and completion checks `PD_CTL_PE_DONE` and status bits defined here.

## Dependencies
Consumed primarily by `crypto4xx_core.c`, `crypto4xx_core.h`, and `crypto4xx_trng.c`. It is independent of higher-level Crypto API logic and instead codifies the hardware contract.

## Integration Points
- Packet descriptor and ring-layout definitions are used directly in DMA-coherent allocations.
- PRNG and TRNG control/status constants are used by both the core RNG implementation and the optional hwrng file.
- Interrupt masks and clear values define ISR behavior in the core file.

## Risks
This file is highly hardware-specific and layout-sensitive. Incorrect bitfield packing or offset edits would not necessarily fail compilation but would break the engine at runtime. The heavy use of packed structs and bitfields also means portability depends on the compiler honoring the exact expected ABI.

## Test/Build Signals
The main signal is runtime bring-up: correct register programming, descriptor completion, and interrupt behavior all depend on these definitions. Because this file has no executable logic, failures usually manifest as hangs, bogus status bits, or corrupted DMA transfers rather than localized test failures.
