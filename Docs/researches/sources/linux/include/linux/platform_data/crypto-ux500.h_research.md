# Research: sources/linux/include/linux/platform_data/crypto-ux500.h

## Purpose
This header carries platform data for ST-Ericsson Ux500 crypto/hash accelerators. It describes DMA plumbing between memory and the crypto/hash engines.

## Important APIs/data structures
- `struct hash_platform_data` stores a DMA filter parameter for memory-to-engine traffic and a `dma_filter` callback for selecting an appropriate DMA channel.
- `struct cryp_platform_data` stores two `stedma40_chan_cfg` descriptors, one for memory-to-engine and one for engine-to-memory transfers.

## Control flow
Board or platform setup fills these structures before the crypto/hash driver probes. The driver uses the provided DMA filter/configuration to request DMA channels and then programs transfers to feed or drain the hardware engine.

## Dependencies
The header includes generic DMA engine definitions and Ux500 DMA40 platform data (`dma-ste-dma40.h`). It therefore depends on the STE DMA40 channel configuration ABI.

## Integration points
Hash and crypto accelerator drivers consume this data during probe. DMA engine channel selection and transfer setup depend directly on the filter callback and `stedma40_chan_cfg` values.

## Risks
Incorrect DMA direction, filter parameter, or channel configuration can silently route data through the wrong DMA request line or prevent acceleration from probing. The `void *mem_to_engine` filter parameter has no type safety.

## Test/build signals
Build signals include availability of DMA engine and STE DMA40 types. Runtime validation should confirm DMA channel acquisition for both directions and successful hash/cipher operation using DMA-backed transfers.
