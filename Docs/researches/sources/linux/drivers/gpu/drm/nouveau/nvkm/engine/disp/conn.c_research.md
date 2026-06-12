# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.c

## Purpose
This file constructs and destroys display connector objects from VBIOS connector records. Its main job is to normalize hotplug-detect information into a GPIO line that the output-detection path can query.

## Important APIs/Data Structures
- `nvkm_conn_new()` allocates a `struct nvkm_conn` and calls the local constructor.
- `nvkm_conn_del()` removes the allocation and clears the caller's pointer.
- `nvkm_conn_ctor()` copies `struct nvbios_connE`, logs connector metadata, translates BIOS HPD bit positions through the static `hpd[]` table, and resolves them via `nvkm_gpio_find()`.

## Control Flow
Construction starts with the BIOS connector entry, saves the display pointer, index, and connector info, and marks `conn->info.hpd` unused. If the original HPD bitmask has a set bit, the constructor converts the bit number to a known DCB GPIO function code, looks up the real GPIO function, and stores the resolved GPIO line. Unknown HPD encodings or failed GPIO lookup leave HPD unused after logging an error.

## Dependencies
It includes `conn.h`, `outp.h`, `priv.h`, `subdev/gpio.h`, and `nvif/event.h`. It uses `nvkm_gpio_find()` and VBIOS connector structures supplied through `conn.h`.

## Integration Points
`nv50_disp_oneinit()` creates connector objects while building the display output topology. `nvkm_outp_detect()` later consumes `outp->conn->info.hpd` to perform HPD-based presence checks before falling back to higher layers for DDC probing.

## Risks
The HPD translation table is fixed and rejects unknown BIOS encodings. A connector with no BIOS data or failed GPIO lookup remains valid but loses HPD acceleration. The constructor mutates `info->hpd` locally while also copying from it, so future changes must preserve the intended normalization.

## Test/Build Signals
Build coverage comes from display oneinit. Runtime signals include connector debug messages, resolved HPD lines for connectors with BIOS HPD data, and correct DP detect behavior when HPD is absent or low.
