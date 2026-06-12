# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-core.c

## Purpose
`vimc-core.c` is the platform driver and topology builder for VIMC. It registers a virtual media device, creates a fixed graph of sensors, debayers, captures, scaler, RGB/YUV input, and lens entities, creates data and ancillary links, and manages module lifetime.

## Important APIs and Data Structures
Important structures are `vimc_data_link`, `vimc_ancillary_link`, and `vimc_pipeline_config`. Static arrays `ent_config`, `data_links`, and `ancillary_links` describe the topology. Module parameter `allocator` selects vmalloc or dma-contig capture buffers. Key functions include `vimc_add_subdevs()`, `vimc_create_links()`, `vimc_register_devices()`, `vimc_probe()`, and `vimc_remove()`.

## Control Flow
Module init registers a static platform device and platform driver. Probe finds the VGA font for TPG text, optionally sets a DMA mask for dma-contig allocation, allocates `vimc_device`, initializes media and V4L2 devices, creates all entities through their type callbacks, creates media links, registers the media device, and exposes subdev nodes. Remove unregisters entity video/subdevs, unregisters the media device, unregisters the V4L2 device, and drops the V4L2 device reference.

## Dependencies
The file depends on Linux platform, module, DMA mapping, font support, media-device, V4L2-device, TPG, and all VIMC entity type declarations from `vimc-common.h`.

## Integration Points
This is the root integration point for all VIMC entity files. The topology arrays name and wire the entities whose implementations live in `vimc-sensor.c`, `vimc-debayer.c`, `vimc-scaler.c`, `vimc-capture.c`, and `vimc-lens.c`.

## Risks
Topology indices in `data_links` and `ancillary_links` must match `enum vimc_data_link_ents` and `ent_config`; drift creates invalid links. Error unwinding spans media, V4L2, and entity-specific release paths, so double release or missed unregister paths require care. The release callback is set only after successful registration, making probe failure and remove release paths intentionally different.

## Test and Build Signals
Build should link all `vimc-y` objects and resolve each entity type symbol. Runtime signals include module load success, media graph enumeration, expected immutable and mutable links, lens ancillary links, subdev node registration, and capture streaming through configured pipelines.
