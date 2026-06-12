# Research: sources/linux/drivers/iio/adc/meson_saradc.c

## Purpose
This file implements the Amlogic Meson SAR ADC platform driver. It supports multiple SoC generations, voltage channels, internal mux-derived calibration channels, optional temperature sensor channel, IRQ-driven single-sample reads, calibration using internal VDD fractions, BL30 coexistence locking, clock tree setup, regulator control, suspend/resume, and SoC-specific register quirks.

## Important APIs/data structures
- Register macros define the SAR ADC control, channel list, averaging, FIFO, mux, delay, delta/temperature, and newer undocumented register fields.
- `struct meson_sar_adc_param` captures SoC-specific behavior: BL30 integration, clock rate, resolution, regmap range, temperature trimming, VREF selection, ring-counter handling, EOC/CMV bits, and MPLL workaround.
- `struct meson_sar_adc_data` pairs match data name with params.
- `struct meson_sar_adc_priv` stores regmap, regulator, clocks, internal clock gate/divider, completion, mutex, calibration coefficients, temperature eFuse data, TSC regmap, and current channel-7 mux selection.
- IIO channel tables expose regular voltage channels, internal mux channels, and optionally temperature.

## Control flow
Probe matches SoC data, maps MMIO into regmap, requests the shared IRQ, gets clocks and VREF regulator, initializes an internal ADC clock for older SoCs when needed, reads temperature calibration if supported, selects the channel table, initializes hardware registers and clocks, enables hardware, performs two-point calibration using internal VDD/4 and 3*VDD/4 mux channels, registers the IIO device, and stores platform data.

IIO reads lock hardware ownership, clear FIFO, configure averaging and the requested channel/mux, start the sample engine, wait for IRQ completion, validate exactly one FIFO entry and matching channel ID, calibrate the raw value, stop the engine, unlock, and return raw or averaged raw data. Scale and temperature offset/scale are computed from VREF, resolution, and SoC temperature parameters. Suspend disables hardware and core clock; resume re-enables both.

## Dependencies
The driver depends on platform devices, OF match data, MMIO regmap, IRQs, regulators, clocks and clock providers, syscon/regmap for temperature coefficient bit 4 on some SoCs, nvmem temperature calibration, IIO direct mode, completions, mutexes, and power-management helpers.

## Integration points
It binds to Amlogic compatibles from `amlogic,meson8-saradc` through `amlogic,meson-s4-saradc`. Device tree must supply MMIO, IRQ, `clkin`, `core`, optional `adc_clk`/`adc_sel`, `vref`, and possibly nvmem/syscon resources for temperature calibration. Userspace sees channel labels such as `channel-N`, internal mux labels such as `0.25vdd`, and `temp-sensor` when calibration is available.

## Risks
BL30 arbitration and lock bits are platform-sensitive; broken firmware ownership can affect enable/disable paths. Calibration failure is only warned, leaving default scale/bias. Channel 7 is multiplexed between external input and internal calibration sources, so mux restoration matters. Temperature support depends on eFuse/nvmem validity and optional HHI register access. In the local snapshot, `enum meson_sar_adc_channel_index` contains a duplicated `NUM_CHAN_5` enumerator, which is a build-blocking defect.

## Test/build signals
Build signals include all SoC match-data tables compiling, PM ops, clock-provider helpers, nvmem, syscon, and IIO paths. Runtime tests should cover probe on old and new regmap ranges, IRQ completion and FIFO validation, raw and averaged reads, scale from VREF, two-point calibration, temperature channel availability from eFuse, suspend/resume, BL30-integrated SoCs, and the MPLL workaround path on GXLX.
