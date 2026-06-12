# Research: sources/linux/sound/soc/codecs/tlv320dac33.h

## Purpose

This header defines the TLV320DAC33 register addresses, bit masks, FIFO threshold encoding helpers, and clock source IDs used by the DAC33 ASoC codec driver.

## Important APIs/Data Structures

- Register constants cover power, PLL, internal oscillator, serial audio interface, FIFO thresholds and IRQ modes, DAC control, ASRC, interpolation, output amplifier, line routing, oscillator trim, and device ID registers.
- Bit definitions describe power gates, audio interface master/format/word length fields, FIFO behavior, FIFO IRQ masks and modes, DAC sample/source controls, ASRC reference selection, interrupt polarity, DAC power/gain fields, analog soft-step bits, and threshold packing.
- `TLV320DAC33_MCLK` and `TLV320DAC33_SLEEPCLK` are DAI sysclk source IDs.

## Control Flow

The header contains no executable logic. Its constants drive the strict register-write sequences and controls implemented in `tlv320dac33.c`.

## Dependencies

The header is standalone and uses preprocessor constants only. It is included by the DAC33 C file.

## Integration Points

The C driver uses this header for every hardware register access, DAPM supply bit, PCM format configuration, FIFO mode setup, ASRC configuration, and sysclk source selection. Machine drivers may depend on the clock ID constants when calling `set_sysclk()`.

## Risks

Many register fields are tightly tied to the DAC33 datasheet and some reserved ranges are represented by gaps in comments rather than types. Incorrect threshold packing with `DAC33_THRREG()` or wrong use of FIFO IRQ mode macros can directly affect FIFO stability. Clock ID constants form an external mini-ABI with machine drivers.

## Test/Build Signals

Build validation is successful compilation of `tlv320dac33.c`. Runtime validation is indirect: oscillator setup, FIFO threshold writes, ASRC setup, and sysclk source selection must produce stable playback on hardware.
