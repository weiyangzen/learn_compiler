# Research: sources/linux/sound/soc/codecs/inno_rk3036.h

## Purpose
`inno_rk3036.h` defines the register offsets and bitfield constants used by the RK3036 Inno codec driver. It is the hardware contract for reset, I2S interface mode, DAC framing, DAC/headphone power, headphone gain, anti-pop, mute/switch fields, and capacitor charge/discharge current control.

## Important APIs and Data Structures
- Register offsets `INNO_R00` through `INNO_R10` describe a sparse MMIO register layout with 32-bit regmap stride.
- Reset and work constants in `INNO_R00` control codec system and digital core reset.
- `INNO_R01`, `INNO_R02`, and `INNO_R03` fields describe clock provider mode, pin direction, DAC audio format, word length, LR clock polarity, bit clock polarity, DAC reset/work, and frame word length.
- `INNO_R04` through `INNO_R06` define DAC power, VREF, clock, headphone enable/work, zero-cross, HiLo VREF, DAC enable, and precharge/discharge controls.
- `INNO_R07`/`INNO_R08` headphone gain constants define the 0 dB and -39 dB range used by the TLV control.
- `INNO_R09` defines anti-pop, mute, and DAC-to-output switch fields. `INNO_R10_MAX_CUR` composes all charge-current enable bits.

## Control Flow
The header has no executable flow. Its constants are consumed by `inno_rk3036.c` in DAI format setup, hw_params, DAPM widget declarations, custom anti-pop control handling, reset, and bias-level charging/discharging.

## Dependencies
The file has no includes and relies on kernel `BIT()` availability through the including C file. It is tightly coupled to the RK3036 codec register layout and assumes the driver uses a 32-bit register stride matching these offsets.

## Integration Points
Only the RK3036 codec C driver includes this header in the listed scope. Any future support for closely related Inno codecs would need either compatible register definitions here or a separate header to avoid mixing bit meanings.

## Risks
Several bitfield names are used directly in DAPM widgets and update masks, so an incorrect shift or mask would produce silent power-routing or format failures. The comment typo `"bit filed"` and `"ANITPOP"` names are harmless but can be copied into future code. Because constants encode active-low/active-high behavior as raw values, callers must still use the correct DAPM invert flag.

## Test and Build Signals
The header is validated through successful compilation of `inno_rk3036.c` and runtime register traces: reset writes to `INNO_R00`, DAI format writes to `INNO_R01`-`INNO_R03`, DAPM power writes to `INNO_R04`-`INNO_R06`/`INNO_R09`, and bias writes to `INNO_R10`/`INNO_R06`.
