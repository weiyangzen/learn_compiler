# Research: sources/linux/drivers/dma/sh/shdma.h

## Purpose
This header defines the private data structures shared by the legacy Renesas SuperH DMA engine implementation in `shdmac.c`. It bridges the generic SHDMA base library with SH-DMAE-specific register state, platform data, and embedded descriptor layout.

## Important APIs/Data Structures
- `SH_DMAE_MAX_CHANNELS` and `SH_DMAE_TCR_MAX` provide the implementation limits used by the driver.
- `struct sh_dmae_chan` wraps a generic `struct shdma_chan` with SH-DMAE-specific state: matched slave configuration, transfer-size shift, MMIO base, unique IRQ name buffer, PM error storage, and resolved slave address.
- `struct sh_dmae_device` embeds `struct shdma_dev` and adds platform data, channel pointer table, register base addresses, and controller-specific CHCR offset / IE-bit configuration.
- `struct sh_dmae_regs` is the minimal hardware register image used for prepared transfers (`sar`, `dar`, `tcr`).
- `struct sh_dmae_desc` combines that register image with an embedded `struct shdma_desc`, which is what allows `shdma-base.c` to allocate and manipulate SH-DMAE descriptors generically.
- Helper macros such as `to_sh_chan()` and `to_sh_dev()` are the primary integration surface for the companion C file.

## Control Flow
- The header itself contains no runtime logic, but it shapes the control flow in `shdmac.c` and `shdma-base.c` by determining what the controller-specific embedded descriptor looks like and what per-channel/per-device state is available to low-level hooks.
- The base library allocates arrays sized by `sizeof(struct sh_dmae_desc)` and later recovers the embedded `shdma_desc` through the controller’s `embedded_desc` hook. That design depends directly on these struct definitions.

## Dependencies
- Public DMA/SHDMA types from `linux/sh_dma.h`, `linux/shdma-base.h`, `linux/dmaengine.h`, and standard IRQ/list declarations.
- The header assumes the existence of platform data types such as `struct sh_dmae_slave_config`, `struct sh_dmae_pdata`, and `struct sh_dmae_channel` from the SH DMA public headers.

## Integration Points
- Included by `shdmac.c` to define all controller-private state.
- Indirectly consumed by `shdma-base.c` through controller hooks that operate on embedded `struct sh_dmae_desc` objects.
- Encodes the memory contract between SH-DMAE probe code, IRQ paths, and descriptor preparation code.

## Risks
- The header-level limits are hard-coded; mismatches with platform data or hardware capabilities would surface as probe-time truncation or ignored channels.
- The `to_sh_desc` / `tx_to_sh_desc` macros refer to `struct sh_desc`, while the file defines `struct sh_dmae_desc`; if unused this is harmless, but if compiled into active code elsewhere it would be a maintenance trap.
- Because the embedded descriptor layout is a contract with the generic base library, any field reordering or size changes here would affect allocation and casting logic across the SHDMA stack.

## Test/Build Signals
- This header has no standalone build or test path; correctness is signaled by successful compilation of `shdmac.c` and by runtime behavior of the SH DMA engine driver.
- The concise scope and absence of inline helpers make it mostly a data-layout contract rather than a logic-bearing component.
