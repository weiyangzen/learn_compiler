# Research: sources/linux/include/linux/sh_dma.h

## Purpose
`sh_dma.h` defines platform data and register bit constants for the SuperH DMA engine driver. It describes DMA slaves, per-peripheral channel configuration, per-channel register layout, controller-wide platform data, and common DMAOR/CHCR bit definitions.

## Important APIs/data structures
- `struct sh_dmae_slave` wraps the base `struct shdma_slave` used by SH DMA client filtering.
- `struct sh_dmae_slave_config` maps a `slave_id` to a DMA address, channel control bits, and MID/RID request selector.
- `struct sh_dmae_channel` describes channel register offsets, DMARS offsets, channel clear offsets, and bit positions.
- `struct sh_dmae_pdata` aggregates slave and channel arrays, transfer-size field layout, DMAOR initialization, CHCR interrupt-enable bit, register-size quirks, and controller capability flags.
- Macros such as `DMAOR_AE`, `DMAOR_NMIF`, `DMAOR_DME`, `DM_INC`, `SM_FIX`, `RS_AUTO`, `CHCR_DE`, `CHCR_TE`, and `CHCR_IE` define controller and channel control bits.

## Control flow
The header itself has no executable logic. Platform code supplies `sh_dmae_pdata`; the DMA engine driver uses it during probe to discover channels, configure transfer-size encoding, bind slave IDs to request lines and addresses, initialize DMAOR, and program CHCR for transfer direction and interrupt behavior.

## Dependencies
It includes DMA engine definitions, lists, the SH DMA base library, and kernel types. It references `struct device` and embeds `struct shdma_slave` from `shdma-base.h`.

## Integration points
This file connects board/SoC DMA platform data with the SH DMA engine implementation and the generic DMA engine API. Serial, audio, storage, or other peripheral drivers can request slave DMA using IDs that correspond to `sh_dmae_slave_config` entries.

## Risks
Incorrect transfer-size masks/shifts or channel offsets can cause invalid register programming. `slave_only`, `no_dmars`, `chclr_present`, and similar flags affect driver behavior for substantial hardware differences. Address increment/fixed mode bits must match transfer direction and peripheral semantics.

## Test/build signals
Build signals include SH DMA engine and client drivers. Runtime tests should cover memory copy where supported, slave DMA to/from configured peripherals, interrupt completion via `CHCR_IE`, channel reset/clear behavior, DMAOR initialization, transfer-size encoding, and hardware variants with or without DMARS/CHCLR.
