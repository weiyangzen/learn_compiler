# Research: sources/linux/include/linux/mfd/cs42l43-regs.h

## Purpose
This header is the large register and bitfield map for the Cirrus Logic CS42L43 mixed-signal audio/MFD device. It is consumed by core, audio, GPIO, SoundWire, SPI bridge, headphone, amplifier, and firmware-management code.

## Important APIs/data structures
- Register constants cover ID/reset, drive controls, GPIO, clocks/PLL/sample rates, PDM/ADC/ASP, mixers, ASRC/ISRC/EQ/SPDIF/amps, headset detection, SPI master/bridge, DAC/headphone, coefficient control, interrupt/mask/shadow banks, boot control, MCU firmware state, and RAM limits.
- Bitfield macros provide mask/shift pairs for device ID, reset key, pin drive strength, GPIO direction/status, PLL configuration, sample-rate selectors, ASP timing and channel slots, mixer source/volume, block enables, headset/mic-detect thresholds, SPI transfer/status fields, headphone volume/load-detect, EQ start/mute, and interrupt status bits.
- `CS42L43_DEVID_VAL` and `CS42L43_SFT_RESET_VAL` are key identity/control constants.

## Control flow
There are no functions. Runtime control is regmap-driven: core code verifies ID/reset, configures boot/firmware state, and child drivers use register/mask pairs to program functional blocks. Interrupt drivers use INT/MASK/SHADOW addresses and per-bit masks to expose events.

## Dependencies
The header has no explicit includes but relies on plain integer macros only. It is paired with `cs42l43.h`, which provides device state and IRQ enum declarations.

## Integration points
The CS42L43 core uses ID, reset, boot, firmware, and interrupt registers. ASoC/audio code uses clocks, ASP/PDM/ADC/DAC/mixer/ASRC/ISRC/EQ/amp fields. GPIO and pinctrl use GPIO and drive-strength fields. SPI bridge code uses the SPI config, transfer, status, TX, and RX registers.

## Risks
The register map spans multiple functional address regions; using a field mask with the wrong register can silently configure unrelated audio/firmware hardware. Many masks require callers to shift values explicitly, so missing shifts or double shifts are likely integration bugs. Firmware/boot status registers near MCU RAM limits should be handled carefully to avoid invalid accesses.

## Test/build signals
Build all CS42L43 core and child drivers. Runtime validation should cover device ID, reset, PLL lock/ready IRQs, audio path setup, GPIO state changes, headset detect IRQs, SPI transfer completion/abort status, firmware download/config indications, and regmap access over the whole declared range.
