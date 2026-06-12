# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.h

## Purpose
- Declares the packed HDMI infoframe representation and helper used by nouveau SOR HDMI callbacks.

## Important APIs/Data Structures
- `struct packed_hdmi_infoframe` contains five 32-bit register payload fields: header, subpacket 0 low/high, and subpacket 1 low/high.
- Declares `pack_hdmi_infoframe()`.

## Control Flow
- This header has no executable flow; packing behavior is implemented in `hdmi.c`.

## Dependencies
- Includes `ior.h` so HDMI callback users share NVKM display/IOR context and integer type definitions.

## Integration Points
- Included by generation files that program HDMI infoframes, notably GK104 and GV100 paths.
- Gives those generation files a common data structure independent of their register addresses.

## Risks
- Structure field order is implicitly coupled to helper packing and hardware register write order.
- The 17-byte packing limit is not visible in the structure itself, so callers must understand `pack_hdmi_infoframe()` semantics.

## Test/Build Signals
- Compile coverage through HDMI-capable generation files validates the declaration.
- Runtime HDMI infoframe correctness indirectly validates structure layout.
