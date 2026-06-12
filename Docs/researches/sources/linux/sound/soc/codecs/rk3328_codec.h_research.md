# Research: sources/linux/sound/soc/codecs/rk3328_codec.h

## Purpose
`rk3328_codec.h` is the private register-definition header for the RK3328 codec driver. It defines the small DAC register window, bit masks, register values, DAI ID, and the table-entry structure used by the playback power sequences in `rk3328_codec.c`.

## Important APIs/Data Structures
Register macros cover reset, DAC init controls, precharge, power, clocks, headphone mixer, DAC select, headphone output control, left/right gain, and pop control. Bit definitions describe reset bypass, digital/system work state, pin direction, master/slave mode, I2S data format, valid data length, word length, DAC reset, bit-clock polarity, precharge/discharge currents, DAC and reference power, zero-crossing, mixer init stages, DAC select, output enable/init/mute, gain masks, and pop state. `RK3328_HIFI` is the DAI ID. `struct rk3328_reg_msk_val` is the compact `{ reg, msk, val }` entry used for open/close sequences.

## Control Flow
The header itself has no runtime control flow. It enables table-driven sequencing by making each playback step a register/mask/value tuple and provides symbolic values used by DAI format, mute, `hw_params`, reset, power-on, and power-off paths.

## Dependencies
The header includes `<linux/bitfield.h>` for bit mask helpers and otherwise relies on normal kernel bit macros. It is consumed by `rk3328_codec.c` only within this file set.

## Integration Points
Every regmap operation in `rk3328_codec.c` uses these macros. The regmap readable/writeable classifiers enumerate the register macros from this header, and the DAI implementation uses the format and width constants to translate ALSA format selections into hardware fields.

## Risks
Register addresses are encoded as `(offset << 2)`, so mixing raw byte offsets with these macros would program wrong addresses. The header contains many active-low or inverted semantic names; callers must use the defined masks/values rather than ad hoc booleans. Since the playback sequences depend on exact ordering and masks, changing a macro can alter depop or mute behavior globally.

## Test/Build Signals
Build validation is successful compilation of `rk3328_codec.c` with no undefined masks or struct fields. Runtime validation is visible when reset, power, pop, mute, and data-width fields produce correct playback behavior and the regmap default/cache setup matches the hardware reset state.
