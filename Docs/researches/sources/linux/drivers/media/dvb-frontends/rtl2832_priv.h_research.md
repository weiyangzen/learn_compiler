# Research: sources/linux/drivers/media/dvb-frontends/rtl2832_priv.h

## Purpose

`rtl2832_priv.h` is the private RTL2832 demodulator definition shared by the implementation. It defines device state, symbolic demod register bitfield IDs, bitfield metadata containers, and tuner-specific initialization tables used by `rtl2832.c`.

## Important APIs/Data Structures

- `struct rtl2832_dev` stores platform data, I2C client, regmap config and handle, I2C mux, DVB frontend, cached lock/status and BER counters, sleep state, delayed I2C-gate work, PID filter bitmap, and slave-TS state.
- `struct rtl2832_reg_entry` maps a symbolic bitfield to a start register and `msb`/`lsb`.
- `struct rtl2832_reg_value` pairs a symbolic register field with a value for init tables.
- `enum DVBT_REG_BIT_NAME` enumerates all demod bitfields used by the driver, from reset and IF controls through AGC, TPS/status, MPEG output, PID path, GPIO, and tuner-specific fields.
- `rtl2832_tuner_init_*` arrays contain AGC/ADC/polarity/spectral-inversion defaults for supported tuners.

## Control Flow

The header has no executable control flow, but it drives the implementation's register access pattern. `rtl2832.c` indexes `registers[]` with the `DVBT_*` enum values and applies the matching init table after common demod setup. The tuner table selected by `pdata->tuner` changes AGC targets, RF/IF polarity, ADC settings, GPIO monitor bits, and spectral inversion defaults before tuning begins.

## Dependencies

It includes regmap, math64, bitops, DVB frontend, integer log, and the public `rtl2832.h`. The register arrays depend on the enum values remaining aligned with the `registers[]` initializer in `rtl2832.c`.

## Integration Points

Only the RTL2832 implementation should use this header. Its tables integrate the demod with tuner drivers indirectly: the USB bridge tells the demod which tuner is present, and these per-tuner demod-side parameters prepare the ADC/AGC path for that tuner.

## Risks

The enum and `registers[]` table are tightly coupled across files. Reordering enum values or adding entries without updating the implementation table can program wrong bitfields. The tuner init arrays encode undocumented hardware constants and often duplicate values across tuners, making accidental edits hard to detect in review. `filters` is an `unsigned long` bitmap for 32 PID slots, which is fine on common targets but still relies on bit indices staying below 32.

## Test/Build Signals

The primary build signal is successful compilation of `rtl2832.c` with no enum/table mismatches. Runtime signals are tuner-specific lock success, correct spectral inversion for R820T/R828D/SI2157 and other tuners, stable AGC-derived strength values, and no regmap access errors from bitfields that span multiple bytes.
