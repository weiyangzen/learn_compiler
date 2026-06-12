# Research: sources/linux/sound/soc/codecs/tlv320adcx140.h

## Purpose
This header defines the TLV320ADCX140 family rates, formats, register addresses, and bit masks used by `tlv320adcx140.c`.

## Important APIs/Data Structures
- `ADCX140_RATES` advertises 44.1 kHz, 48 kHz, 96 kHz, and 192 kHz capture rates.
- `ADCX140_FORMATS` advertises 16-bit, packed 20/24-bit, 24-bit, and 32-bit little-endian formats.
- Register macros cover page select, reset/sleep/shutdown, ASI configuration and channel slots, master clocks, PDM/GPIO/GPI/GPO, interrupts, bias, per-channel config, DSP/DRE/AGC, channel enable, power, status, and phase calibration.
- Bit masks define reset, wake/internal regulator selection, ASI polarity and format, word length, MICBIAS values, power bits, TX offset/fill, PDM edge packing, GPI/GPO/GPIO configuration limits, and maximum channels.

## Control Flow
The header has no executable control flow. Its constants are consumed by `tlv320adcx140.c` in regmap defaults, regmap access tables, DAPM controls/routes, DAI format and word-length programming, power control, and DT property validation.

## Dependencies
The header references ALSA PCM format and rate macros plus kernel `BIT()`/`GENMASK()` style macros through the including C file. It is private to the ADCX140 codec implementation.

## Integration Points
The DAI driver in the C file uses `ADCX140_RATES`, `ADCX140_FORMATS`, and `ADCX140_MAX_CHANNELS`. Board configuration and controls indirectly depend on the register and bitfield definitions here, especially for ASI, GPIO/GPO, MICBIAS, PDM, and power handling.

## Risks
- Typos or wrong masks in this header silently affect hardware programming across the driver.
- The header defines only register-level constants; it does not encode semantic validation for DT values beyond numeric maxima used by the C file.
- Some registers are page-relative flat values used with regmap range translation, so page/window assumptions must remain aligned with the implementation.

## Test/Build Signals
Validation is indirect through compiling and exercising `tlv320adcx140.c`. Runtime I2C traces can confirm that DAI format, word length, power, MICBIAS, GPIO/GPO, and PDM configuration writes target the expected registers and bitfields.
