# Research: sources/linux/drivers/iio/adc/rcar-gyroadc.c

## Purpose

This file implements the Renesas R-Car GyroADC controller as an IIO voltage ADC driver. The controller can front several external ADC models and exposes raw samples, per-channel scale from regulators, sample frequency, and debugfs register reads.

## Important APIs/Data Structures

- `enum rcar_gyroadc_model` distinguishes default hardware from R8A7792/V2H with extra interrupt registers.
- `struct rcar_gyroadc` stores MMIO registers, functional clock, per-channel VREF regulators, selected model/mode, channel count, and sample width.
- Static channel arrays model mode 1 MB88101A, mode 2 ADCS7476-style, and mode 3 MAX1162-style devices.
- `rcar_gyroadc_iio_info` provides `read_raw` and `debugfs_reg_access`.
- OF child matching maps external ADC compatible strings to controller mode, sample width, and channel table.

## Control Flow

Probe allocates IIO state, maps MMIO, gets the `fck` clock, parses child ADC nodes to select one common mode and per-channel VREF supplies, enables supplies and clock, enables runtime PM, initializes timing registers, starts sampling, registers IIO, then autosuspends. Raw reads require a connected VREF, claim direct mode, resume runtime PM, read the realtime data register for the channel, mask to sample width, and autosuspend again. Scale reads obtain regulator voltage and divide by ADC resolution. Runtime suspend stops the controller, and runtime resume restarts it.

## Dependencies

The driver depends on platform MMIO resources, `fck` clock, per-child `vref` regulators, runtime PM, OF child nodes, and IIO direct mode. Supported child compatibles include `fujitsu,mb88101a`, `ti,adcs7476`, `ti,adc121`, `adi,ad7476`, `maxim,max1162`, and `maxim,max11100`.

## Integration Points

The controller node selects the Renesas compatible, while child nodes describe attached ADC chips and VREF supplies. MB88101A is special because it uses one child without a `reg` property and one regulator for all four channels. Debugfs register access allows inspecting controller registers without write support.

## Risks

All child ADCs must use the same mode; mixed modes cause probe failure. Missing VREF regulators make channel parsing fail, so disconnected channels need careful DT representation. Runtime PM wraps reads, so suspend/resume bugs can produce stale zeros. The source snapshot contains an extra closing brace after `rcar_gyroadc_reg_access()`, which is a direct build risk if present in the compiled source.

## Test/Build Signals

Build with Renesas platform, regulator, clock, runtime PM, and IIO support. Runtime validation should include child-mode parsing, MB88101A no-`reg` path, raw reads for each connected channel, scale values matching regulator voltage and sample width, debugfs register reads with alignment/range rejection, and runtime suspend/resume around repeated reads.
