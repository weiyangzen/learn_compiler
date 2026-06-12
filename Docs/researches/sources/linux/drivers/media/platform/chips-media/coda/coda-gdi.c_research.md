# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-gdi.c

## Purpose

`coda-gdi.c` programs CODA960 GDI address mapping registers for linear and tiled frame-buffer layouts. It translates the context-selected `ctx->tiled_map_type` into XY-to-column-address and row/bank/column-to-AXI mapping tables used by the hardware when reading or writing frame planes.

## Important APIs/Data Structures

- `coda_set_gdi_regs(struct coda_ctx *ctx)` is the only exported function. It writes the GDI mapping registers through `coda_write()`.
- `xy2ca_zero_map[]` describes a neutral mapping for linear frame buffers.
- `xy2ca_tiled_map[]` describes macroblock-raster tiled mapping for luma/chroma coordinate bits.
- `rbc2axi_tiled_map[]` maps row/bank/column bits into AXI address bits for the tiled layout.
- `GDI_LINEAR_FRAME_MAP` and `GDI_TILED_FRAME_MB_RASTER_MAP` are declared in `coda.h` and selected by format negotiation in `coda-common.c`.

## Control Flow

`coda_set_gdi_regs()` switches on `ctx->tiled_map_type`. Linear/default mode uses zeroed XY2CA entries and a zero XY2RBC configuration. Tiled macroblock-raster mode selects the tiled XY2CA table and enables `CODA9_XY2RBC_TILED_MAP`, horizontal column-address increment, and fixed 16-by-8 macroblock-derived dimensions in `CODA9_GDI_XY2_RBC_CONFIG`.

After choosing the mapping, the function writes 16 `CODA9_GDI_XY2_CAS_*` registers, clears the bank-address and row-address maps with zero mappings, writes the XY2RBC config register, and if tiled mode is active, writes all 32 `CODA9_GDI_RBC2_AXI_*` entries.

## Dependencies

The file depends on `linux/bitops.h` for `BIT()` and on `coda.h` for `struct coda_ctx`, map-type constants, register names, and `coda_write()`. It assumes CODA9 GDI register definitions are available via `coda_regs.h` included by `coda.h`.

## Integration Points

`coda-bit.c` calls `coda_set_gdi_regs()` before CODA960 BIT encode/decode picture runs. `coda-jpeg.c` also calls it before CODA9 direct JPEG encode/decode runs. `coda-common.c` chooses the map type during `S_FMT`, enabling tiled map for CODA960 NV12 BIT decode or YUYV/VDOA paths unless disabled.

## Risks

- The mapping constants are hardware-specific bit routing tables; small edits can silently corrupt frame addressing.
- Tiled mapping assumes a single chroma plane and CODA960 GDI behavior. Applying it to unsupported pixel formats would produce wrong chroma addresses.
- The default case falls back to linear mode, so invalid `ctx->tiled_map_type` values do not fail loudly.

## Test/Build Signals

Build validation is simple compilation against `coda.h` and CODA9 register definitions. Runtime signals are correct decoded/encoded frame layout for linear NV12/YUV420/YVU420/YUV422P and tiled NV12/YUYV paths, absence of chroma-plane swaps or macroblock scrambling, and no GDI setup timeouts in BIT or JPEG prepare paths.
