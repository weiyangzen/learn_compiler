# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crc907d.c

## Purpose
This file implements CRC capture backend methods for 907d-class display cores. It defines the notifier layout, programs CRC source selection, swaps notifier contexts, reads entries, detects completion/overflow, and exports the `crc907d` function table.

## Important APIs/Data Structures
- `struct crc907d_notifier` and `struct crc907d_entry` describe the 255-entry notifier buffer layout.
- `crc907d_set_src()` programs primary CRC source and context DMA for SOR, PIOR, DAC, RG, SF, or none.
- `crc907d_set_ctx()` updates only the context DMA handle during context flips.
- `crc907d_get_entry()` returns the first output CRC value.
- `crc907d_ctx_finished()` checks status and logs overflow by engine.
- `crc907d` defines buffer size, entry count, and flip threshold.

## Control Flow
Atomic CRC enable calls `set_src()` with the selected output resource and notifier context. Vblank reporting calls `get_entry()` while entries are nonzero. Context flip work calls `set_ctx()` to disconnect and reconnect notifier buffers. Disable calls `set_src()` with none, clearing control before context DMA.

## Dependencies
It depends on DRM CRTC types, common CRC/core/disp/head headers, NVIF push helpers, and NV907D class method/notifier definitions.

## Integration Points
`core907d` and `core917d` attach this backend when debugfs is enabled. The generic CRC orchestrator in `crc.c` uses all callbacks through `struct nv50_crc_func`.

## Risks
The backend always reports `output_crc[0]`, even for RG/SF selections, so source semantics depend on hardware routing into that field. Overflow status decoding covers known bits but logs generic errors for unknown combinations. The fixed 255-entry buffer drives the flip threshold and scheduling.

## Test/Build Signals
Signals include successful CRC enable/disable on 907d/917d cores, nonzero output CRC entries, no overflow status bits under normal capture, and correct context flip behavior before 245 entries.
