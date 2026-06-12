# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-conf-reg.h

## Purpose
`cx231xx-conf-reg.h` defines the cx231xx/Polaris control-register offsets, endpoint masks, power-control bits, AV mode enum, AFE/Colibri register addresses, AFE field values, and Direct IF register/field masks used by the cx231xx AV and stream-control code.

## Important APIs/Data Structures
- Header guard: `_POLARIS_REG_H_`.
- Polaris control-register offsets: `BOARD_CFG_STAT`, `TS_MODE_REG`, `TS1_CFG_REG`, `TS1_LENGTH_REG`, `TS2_CFG_REG`, `TS2_LENGTH_REG`, `EP_MODE_SET`, CIR wake/config registers, `GBULK_BIT_EN`, and `PWR_CTL_EN`.
- Endpoint enable masks: `ENABLE_EP1` through `ENABLE_EP6` map capture endpoints to bits in `EP_MODE_SET`.
- Power masks: `PWR_MODE_MASK`, `PWR_AV_EN`, `PWR_ISO_EN`, `PWR_AV_MODE`, `PWR_TUNER_EN`, `PWR_DEMOD_EN`, `I2C_DEMOD_EN`, and `PWR_RESETOUT_EN`.
- `enum AV_MODE`: `POLARIS_AVMODE_DEFAULT`, `POLARIS_AVMODE_DIGITAL`, `POLARIS_AVMODE_ANALOGT_TV`, and `POLARIS_AVMODE_ENXTERNAL_AV`.
- AFE mode constants: `SINGLE_ENDED`, `LOW_IF`, `EU_IF`, and `US_IF`.
- AFE register map: super-block registers `SUP_BLK_*`, power-down fields `FLD_PWRDN_*`, and per-channel ADC registers for status, calibration, clamp/power, DAC control, DC servo, feedback reset, input selection, preclamp, q-gain, and testbus.
- Direct IF register map: `DIRECT_IF_REVB_BASE` plus `DIF_*` register offsets for PLL, AGC, video/audio override, AV separation, compensation filter, misc control, source phase/gain, BPF coefficients, repeat variance, soft reset, and PLL error.
- Direct IF field masks: `FLD_DIF_*` masks for lock/free-run/frequency, loop gains, AGC thresholds, manual gain, bypass, spectral inversion, audio source selection, BPF coefficients, reset masks, and control IP.

## Control Flow
This header has no executable control flow. It provides constants consumed by C files that perform USB control-register reads/writes, I2C register writes, and bitfield updates.

The most direct flow relationships are:
- `EP_MODE_SET` plus `ENABLE_EP*` are used when stream-control code starts or stops media endpoints.
- `PWR_CTL_EN` plus `PWR_*` and `enum AV_MODE` are used when power-mode code sequences analog TV, digital TV, and external AV hardware.
- `SUP_BLK_*`, `ADC_*`, `INPUT_SEL_MASK`, and `FLD_PWRDN_*` are used by AFE setup and power-control code.
- `DIF_*` and `FLD_DIF_*` are used by standard-specific Direct IF programming and tuner channel-change AGC adjustments.

## Dependencies
- The header itself depends only on the C preprocessor and integer constants.
- It is intended to be included through the cx231xx driver headers and used by implementation files such as the AV core.
- Correct use depends on companion helpers that understand register width, I2C block address, masked writes, and little-endian USB control-register payloads.

## Integration Points
- Stream endpoint masks integrate with `cx231xx_capture_start()`, `cx231xx_start_stream()`, and `cx231xx_stop_stream()`.
- Power bits integrate with `cx231xx_set_power_mode()` and I2C demod-port switching.
- AFE constants integrate with AFE initialization, input muxing, reference-count adjustment, baseband/low-IF setup, and power-down handling.
- Direct IF constants integrate with `cx231xx_dif_set_standard()`, `cx231xx_set_DIF_bandpass()`, `cx231xx_dif_configure_C2HH_for_low_IF()`, and tuner pre/post-channel-change AGC code.

## Risks
- Register constants are hardware ABI. Incorrect values, bit masks, or base offsets can cause silent misconfiguration or make USB devices stop streaming.
- The enum spelling `POLARIS_AVMODE_ENXTERNAL_AV` appears intentionally used by code despite the typo; renaming would break references.
- Field masks are raw masks, not shifts. Callers must use the correct helper or pre-shift values consistently.
- Endpoint comments encode assumed endpoint/media mapping; if PCB configuration differs, hard-coded endpoint masks may not be sufficient.
- The header exposes no type safety for register width, so 8-bit AFE writes and 32-bit DIF writes can be mixed incorrectly by callers.

## Test/Build Signals
- Build signals are primarily compile-time: all users should resolve the same macro names and enum values.
- Runtime validation comes indirectly from AV-core tests: power-mode transitions should set `PWR_CTL_EN` correctly, stream start/stop should toggle `EP_MODE_SET`, AFE register writes should affect the expected channels, and DIF standard programming should produce stable video/audio lock.
- Regression checks should include all endpoint media types, analog/digital/external AV power modes, and multiple TV standards that exercise distinct `DIF_*` register sets.
