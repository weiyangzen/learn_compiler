# Research: sources/linux/include/linux/mfd/wm8400-audio.h

## Purpose

`wm8400-audio.h` is a WM8400 audio register-field definition header. It provides 16-bit bit masks, shifts, widths, and selected encoded values for the codec/audio half of the WM8400 device: power management, digital audio interface format, clocking, DAC/ADC control, GPIO-related audio status, mixers, outputs, anti-pop, microphone bias, and FLL controls.

## Important APIs/Data Structures

- The file exports audio bit definitions for registers such as Power Management 1 to 3, Audio Interface 1 to 4, Clocking 1 to 2, DAC/ADC controls and volumes, input/output mixers, line and speaker mixers, anti-pop registers, microphone-bias controls, and FLL Control 1 to 4.
- Audio interface helpers include word-length encodings `WM8400_AIF_WL_16BITS`, `_20BITS`, `_24BITS`, `_32BITS` and format encodings `WM8400_AIF_FMT_RIGHTJ`, `_LEFTJ`, `_I2S`, `_DSP`.
- Repeated `_MASK`, `_SHIFT`, and `_WIDTH` macros describe field extraction and update boundaries.
- Enable bits such as `WM8400_CODEC_ENA`, `WM8400_SYSCLK_ENA`, ADC/DAC enables, output enables, mixer enables, and FLL bits are intended for direct use with register update helpers.
- The file forward-declares `struct wm8400`; it does not define callable APIs or full data structures.

## Control Flow

There is no executable control flow. The implied codec-driver flow is to combine these field definitions with WM8400 register addresses from the private register header, then update register fields as ALSA SoC controls, DAI format setup, power sequencing, clock setup, mixer routing, and FLL configuration change.

## Dependencies

- Includes `<linux/mfd/wm8400-audio.h>`, which is the same logical path as this file and appears recursive in isolation. Include guards prevent infinite inclusion, but the include is unusual and should be treated carefully if the file is moved or regenerated.
- Uses fixed-width audio register values but does not include a type header because it declares no typed arrays or functions.
- Depends on WM8400 register-address definitions from the private header or another driver-local map to pair these bitfields with concrete register numbers.
- Depends on a regmap or equivalent WM8400 I/O layer for actual register updates.

## Integration Points

- WM8400 codec or ASoC code can use these macros to configure DAI format, bit clock and LRCLK polarity, TDM source/channel selection, ADC/DAC companding, loopback, clock dividers, and FLL parameters.
- Mixer and output-route definitions integrate with audio routing controls and power sequencing.
- Anti-pop, VMID, VREF, microphone bias, and thermal bits integrate with bias-level transitions and jack/microphone detection behavior.
- The forward declaration of `struct wm8400` lets audio code refer to the core device type without pulling in the private structure definition.

## Risks

- The header is a dense register-map contract; a wrong mask, shift, or encoded value directly misprograms hardware.
- Many fields share registers, so callers must use masked updates instead of blind writes unless they intentionally set the whole register.
- The self-include line is non-standard; although protected by the include guard, it may confuse tooling or generated dependency analysis.
- Encoded macros assume caller-supplied values already use the correct units and ranges; the header does not validate dividers, FLL parameters, gains, or route combinations.

## Test/Build Signals

- Build signal is inclusion by the WM8400 audio/codec driver without redefinition or recursive-include issues.
- Static validation should compare field masks, shifts, and widths against datasheet-derived register defaults or any generated register tables.
- Runtime validation requires codec register readback and audio tests covering DAI formats, clock/FLL setup, ADC/DAC paths, output routing, and bias transitions.
