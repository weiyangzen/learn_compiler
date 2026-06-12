# Research: sources/linux/drivers/media/tuners/mc44s803_priv.h

## Purpose
Defines MC44S803 hardware constants, register addresses, bit masks, bit shifts, packing macros, and private state for the MC44S803 driver.

## Important APIs/Data Structures
Constants include oscillator and IF frequencies, register numbers, field masks/shifts for power, oscillator, reference dividers, mixer, reset, LO, circuit adjustment, digital tune, AGC, data-register reads, LNA gain, and ID fields. `MC44S803_REG_SM` packs a shifted field value and `MC44S803_REG_MS` extracts a field. `struct mc44s803_priv` stores config, I2C adapter, frontend, and cached frequency.

## Control Flow
No executable code is present. `mc44s803.c` uses the macros to construct every 24-bit register write and to extract the ID field during attach.

## Dependencies
Requires public `struct mc44s803_config` from `mc44s803.h` and DVB/I2C types from the including source.

## Integration Points
Private to the MC44S803 implementation. It translates datasheet-level bitfields into the driver's I2C register-word programming.

## Risks
Bit masks and shifts are dense and hardware-specific; a single wrong value can corrupt multi-field writes. The read path depends on `MC44S803_REG_DATAREG` indirection and correct `MC44S803_D` packing.

## Test/Build Signals
Compile coverage validates macro usage. Runtime ID reads, init, and tune operations exercise the packing/extraction macros across major register groups.
