# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.h

## Purpose
This header defines register offsets, bit masks, field builders, and constants for the Synopsys HDMI receiver controller, HDMI PHY, Rockchip GRF integration, DMA engine, packet decoder, SCDC, HDCP, audio, and CEC blocks used by the HDMI RX implementation.

## Important APIs/Data Structures
The public helper macros are `UPDATE()` and `HIWORD_UPDATE()`, which build bitfield values with ordinary masks and Rockchip-style hiword-write masks. Most content is `#define` data: system GRF offsets, PHY internal register addresses, controller registers, interrupt status/mask/clear registers, DMA configuration/status registers, packet decoder registers, and CEC register fields.

The main C file relies on constants such as `GLOBAL_SWENABLE`, `PHY_CONFIG`, `SCDC_CONFIG`, `DMA_CONFIG*`, `DMA_STATUS*`, `MAINUNIT_*_INT_*`, `AVPUNIT_*_INT_*`, `PKT_2_INT_*`, and `CEC_*` registers. The CEC companion uses the CEC register and interrupt definitions from this header.

## Control Flow
The header has no executable control flow. Its constants determine how runtime code sequences PHY reset, SCDC setup, controller enablement, EDID access, DMA programming, interrupt masking/clearing, and CEC transmit/receive operations.

## Dependencies
It includes Linux bitfield and bitops helpers plus `linux/hw_bitfield.h` for hiword write-mask field construction. It depends on source files using these definitions with `readl()`, `writel()`, and regmap operations.

## Integration Points
This file is the register contract between `snps_hdmirx.c`, `snps_hdmirx_cec.c`, and the RK3588/Synopsys hardware. GRF constants are used through regmap, HDMI controller constants through MMIO, and CEC constants through the CEC adapter implementation.

## Risks
Register headers are high blast-radius: incorrect masks or offsets can silently break PHY bring-up, timing detection, DMA, interrupts, or CEC. There is a duplicated `OPMODE_STS_MASK` definition in the visible section, which may not break compilation if identical but signals maintenance risk. Because many masks are consumed in read-modify-write sequences, field width mistakes can corrupt adjacent hardware state.

## Test/Build Signals
Compile success validates macro syntax and duplicate-definition tolerance. Hardware bring-up tests should exercise PHY configuration, SCDC updates, EDID memory access, DMA interrupts, HDMI packet interrupts, and CEC interrupts because those paths cover most register groups defined here.
