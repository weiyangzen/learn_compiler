# Research: sources/linux/sound/soc/fsl/fsl_micfil.h

## Purpose

`fsl_micfil.h` defines the MICFIL register map, control/status bitfields, hardware voice activity detector fields, FIFO and DMA constants, and version/parameter structures used by the MICFIL capture driver.

## Important APIs/Data Structures

- Register offsets cover core control/status, FIFO control/status, data channels, DC remover, output control/status, FSYNC, VERID/PARAM, and HWVAD registers.
- CTRL1 helpers control module disable, PDM enable, software reset, debug/doze behavior, DMA/IRQ selection, error interrupt enable, and per-channel enable.
- CTRL2 helpers control decimation bypass, quality selector, CIC OSR, and clock divider.
- Status and FIFO macros define channel flags, low-frequency status, FIFO overflow/underflow, and write-one-to-clear status fields.
- DC remover macros encode per-channel two-bit cutoff/bypass settings.
- VERID/PARAM macros expose hardware capability discovery for HWVAD, DC bypass features, low power mode, FIFO pointer width, and microphone pairs.
- HWVAD macros encode detector channel, CIC OSR, init time, reset/enable, HPF, frame time, gains, noise filter behavior, zero-crossing detection, and status flags.
- `struct fsl_micfil_verid` and `struct fsl_micfil_param` hold decoded hardware version/capability data.

## Control Flow

This header does not execute code. `fsl_micfil.c` uses the definitions during probe capability reads, DAI probe defaults, `hw_params` clock/quality programming, trigger start/stop, HWVAD initialization, IRQ flag handling, and regmap access classification.

## Dependencies

The header depends on Linux bit helpers such as `BIT()` and `GENMASK()` through includers. It is hardware-specific and paired directly with the MICFIL register layout implemented in `fsl_micfil.c`.

## Integration Points

The register offsets feed DMA address setup for channel data, regmap defaults/access callbacks, ALSA controls, interrupt handlers, and runtime PM restore. The decoded VERID/PARAM structs let SoC variants with `use_verid` adapt behavior to discovered hardware capabilities.

## Risks

Write-one-to-clear status fields share registers with live status, so masks must be exact. FIFO data register offsets vary on i.MX943 through a driver-side offset, making the base definitions sensitive to SoC adjustments. HWVAD control fields require ordering constraints when MICFIL is not running. Constants such as FIFO length, IRQ line count, retry/sleep ranges, and DMA maxburst affect hardware timing and DMA stability.

## Test/Build Signals

Compile signals are successful macro use from `fsl_micfil.c`. Runtime signals include correct VERID/PARAM decoding, expected channel data register addresses, accurate regmap readable/writable/volatile behavior, clean IRQ flag clearing, and working HWVAD control/status transitions.
