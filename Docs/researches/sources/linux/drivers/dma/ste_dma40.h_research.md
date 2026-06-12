# Research: sources/linux/drivers/dma/ste_dma40.h

## Purpose
This header defines the public configuration contract for the ST-Ericsson DMA40 driver. Client code passes `struct stedma40_chan_cfg` into the filter path so `ste_dma40.c` can decide whether a channel should run in logical, physical, or operation mode, how source and destination halves are wired, and whether special behaviors such as fixed-channel selection, high priority, or realtime mode are enabled.

## Important APIs/Data Structures
- `struct stedma40_half_channel_info` captures per-endpoint transfer properties: endianness, `enum dma_slave_buswidth`, burst size (`psize`), and whether the endpoint is flow-controlled.
- `struct stedma40_chan_cfg` is the main consumer-facing object. It carries the DMA direction, priority/realtime flags, `enum stedma40_mode`, `enum stedma40_mode_opt`, peripheral device type, half-channel settings, and optional fixed physical channel selection.
- `enum stedma40_mode` and `enum stedma40_mode_opt` encode the top-level controller mode and the hardware submode selections later translated by `d40_get_prmo()` in `ste_dma40.c`.
- Macros such as `STEDMA40_MAX_SEG_SIZE`, `STEDMA40_PSIZE_*`, and `STEDMA40_ESIZE_*` define hardware-facing size encodings reused by `ste_dma40_ll.c`.

## Control Flow
There is no executable logic here, but this file sits on the front edge of the DMA40 channel lifecycle:
1. A client or OF translation path populates `struct stedma40_chan_cfg`.
2. `stedma40_filter()` validates or copies that configuration into `struct d40_chan`.
3. `d40_alloc_chan_resources()` and the low-level helpers derive register defaults and descriptor layouts from these enums and fields.

## Dependencies
- Depends on DMAEngine core types, especially `enum dma_transfer_direction` and `enum dma_slave_buswidth`.
- Feeds directly into `ste_dma40.c` and `ste_dma40_ll.c`.
- Uses Linux scalar types and booleans from common kernel headers pulled transitively through users.

## Integration Points
- OF translation in `d40_xlate()` constructs a `struct stedma40_chan_cfg` from phandle arguments.
- Client-driver filter requests use this structure to claim DMA channels.
- Low-level register builders `d40_log_cfg()` and `d40_phy_cfg()` consume these fields to encode hardware register words.

## Risks
- `dev_type` is overloaded: it identifies a peripheral request line for slave mode and is also forced to `-1` for memory-only memcpy cases. Misuse can break allocation and event-line mapping.
- `psize` and `data_width` are raw hardware encodings; mismatched source/destination widths or illegal burst values are only caught later in validation/preparation logic.
- Fixed-channel requests (`use_fixed_channel`) can fail if the requested physical channel does not match the expected event group.

## Test/Build Signals
- Build signal is primarily compile-time: this header must match the users in `ste_dma40.c` and `ste_dma40_ll.c`.
- Runtime validation occurs indirectly through `d40_validate_conf()`, `d40_allocate_channel()`, and descriptor-preparation routines that reject unsupported alignments and directions.
