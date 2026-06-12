# Research: sources/linux/drivers/ata/pata_falcon.c

## Purpose
`pata_falcon.c` is a platform libata driver for Atari Falcon and Q40/Q60 PATA hardware. It exposes a single PIO-only ATA port, optionally byte-swaps block data depending on a module parameter, and can fall back to polling if no IRQ resource is present.

## Important APIs and data structures
- `pata_falcon_swap_mask` is the main tunable; it selects which drives should have data word-swapped for block transfers.
- `pata_falcon_data_xfer()` performs raw 16-bit PIO transfer and conditionally uses swap-aware accessors for non-passthrough ATA block I/O.
- `pata_falcon_set_mode()` forces enabled devices to PIO0 semantics from libata's perspective.
- `pata_falcon_init_one()` handles both memory-mapped Falcon-style and I/O-resource-backed Q40 layouts, fills the ATA register map, and decides whether to enable IRQ-driven or polling mode.

## Control flow
1. Platform probe requests optional I/O resources plus mandatory memory resources and allocates a one-port host.
2. It chooses address layout details based on whether legacy I/O resources are present, sets `ATA_FLAG_NO_IORDY`, and stores the per-controller swap bitmask in `ap->private_data`.
3. If an IRQ resource exists, activation uses `ata_sff_interrupt`; otherwise the port is marked `ATA_FLAG_PIO_POLLING`.
4. Runtime data movement goes through `pata_falcon_data_xfer()`, where swap behavior depends on command class and the configured mask.
5. Removal simply detaches the host.

## Dependencies
The driver depends on platform resources, Atari-specific headers and interrupt definitions, raw swapped and unswapped 16-bit transfer helpers, and generic libata SFF support. There is no DMA support.

## Integration points
It integrates with libata by supplying a custom `sff_data_xfer` and by predeclaring the controller as PIO-only through `set_mode`. It also adapts to two hardware layouts in one probe path.

## Risks
Data swapping is the obvious risk area; the code tries to restrict swapping to normal ATA block requests, but misclassification could garble payload data. The driver also assumes preconfigured timing and does not program the controller, so unusual boards rely on firmware or hardware defaults.

## Test/build signals
Build signals are simple: one platform driver and one read-only module parameter. Runtime validation should cover swapped versus unswapped devices, IRQ versus polling mode, and both Falcon and Q40 resource layouts.
