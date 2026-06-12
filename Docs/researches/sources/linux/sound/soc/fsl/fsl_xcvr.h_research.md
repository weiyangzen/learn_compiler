# Research: sources/linux/sound/soc/fsl/fsl_xcvr.h

## Purpose
`fsl_xcvr.h` is the hardware contract for the NXP XCVR ALSA SoC DAI driver. It defines register offsets, FIFO geometry, operating modes, interrupt bits, datapath controls, PHY/PLL register maps, channel-status encodings, and memory-layout constants used by the implementation that programs SPDIF, ARC, and eARC transceiver hardware.

## Important APIs/Data Structures
- Mode constants `FSL_XCVR_MODE_SPDIF`, `FSL_XCVR_MODE_ARC`, and `FSL_XCVR_MODE_EARC` identify the transport personality.
- FIFO constants such as `FSL_XCVR_FIFO_SIZE`, `FSL_XCVR_FIFO_WMK_RX`, `FSL_XCVR_FIFO_WMK_TX`, and `FSL_XCVR_MAXBURST_*` define DMA-facing sizing.
- Register offsets cover top-level XCVR registers, RX/TX datapath registers, channel-status registers, PLL/PHY address-indirect registers, and GP PLL registers.
- Bitfield macros such as `FSL_XCVR_EXT_CTRL_*`, `FSL_XCVR_IRQ_*`, `FSL_XCVR_RX_DPTH_CTRL_*`, and `FSL_XCVR_TX_DPTH_CTRL_*` encode reset, FIFO, interrupt, status, datapath, parity, preamble, and timestamp controls.

## Control Flow
This header has no executable control flow. Its definitions are consumed by the XCVR driver when it maps registers, configures DMA watermarks, resets datapaths, services interrupts, programs channel-status data, and toggles PHY/PLL controls.

## Dependencies
- Assumes Linux bit helpers such as `BIT()` and `GENMASK()` are visible through including C files.
- The constants are hardware-specific and depend on the XCVR register layout matching these offsets and bit positions.

## Integration Points
- Integrates with the FSL XCVR DAI implementation and any regmap/raw-MMIO access layer used by that driver.
- The FIFO address and watermark definitions drive DMA slave configuration.
- Channel-status sample-rate and channel-count macros bridge ALSA stream parameters to SPDIF/eARC channel-status words.

## Risks
- Incorrect offsets or bit masks can cause silent hardware misconfiguration, especially for reset, DMA disable, and PHY/PLL control bits.
- The header does not validate register access ordering; callers must respect hardware reset, sleep, and interrupt-clear sequences.
- Macros that take arguments do not range-check inputs before shifting or masking.

## Test/Build Signals
- Build signal is successful compilation of the XCVR driver that includes this header.
- Runtime signals include correct interrupt handling, stable DMA watermarks, valid SPDIF/eARC channel status, and successful PHY/PLL bring-up.
- There are no direct unit tests in this header; coverage comes from the consuming driver and hardware playback/capture tests.
