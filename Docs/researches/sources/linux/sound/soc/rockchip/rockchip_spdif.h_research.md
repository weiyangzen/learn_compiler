# Research: sources/linux/sound/soc/rockchip/rockchip_spdif.h

## Purpose
This header defines the Rockchip S/PDIF register offsets and bitfield helpers used by the Rockchip S/PDIF transmitter driver. It abstracts configuration, DMA, transfer start, sample data, validity/user/channel-status registers, and version offset.

## Important APIs/data structures
There are no functions or structures. Important macros include `SPDIF_CFGR_CLK_DIV`, `SPDIF_CFGR_CLR_*`, `SPDIF_CFGR_CSE_*`, `SPDIF_CFGR_ADJ_*`, `SPDIF_CFGR_HALFWORD_*`, `SPDIF_CFGR_VDW_*`, `SPDIF_DMACR_TDE_*`, `SPDIF_DMACR_TDL`, `SPDIF_XFER_TXS_*`, and register offsets such as `SPDIF_CFGR`, `SPDIF_DMACR`, `SPDIF_XFER`, `SPDIF_SMPDR`, and `SPDIF_CHNSRn(x)`.

## Control flow
The header has no direct control flow. The C driver uses these macros in probe-time regmap configuration, `hw_params` format setup, channel status programming, and trigger-time DMA/transfer enablement.

## Dependencies
The macros use kernel bitfield helpers `BIT`, `GENMASK`, and `FIELD_PREP` through the including file. The names and offsets are hardware-specific and must remain synchronized with the Rockchip S/PDIF block.

## Integration points
`rockchip_spdif.c` includes this file directly. The readable/writeable/volatile register tables in the C driver are built from these offsets, and the channel-status loop writes `SPDIF_CHNSRn(i)`.

## Risks
The macro `SDPIF_CFGR_VDW_MASK` appears with transposed letters but is used consistently by `SPDIF_CFGR_VDW`; external users could be confused if they expect `SPDIF_`. `SPDIF_CFGR_CLK_DIV(x)` subtracts one from the passed divider, so callers must never pass zero. Incorrect field values can silently generate invalid S/PDIF framing.

## Test/build signals
Compilation of `rockchip_spdif.c` verifies macro availability. Runtime validation is indirect: correct mclk division, width selection, DMA threshold, transfer start, and channel-status register writes when playing supported PCM formats.
