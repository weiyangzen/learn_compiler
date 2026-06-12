# Research: sources/linux/sound/soc/codecs/ab8500-codec.h

## Purpose
This header defines the AB8500 codec register map, supported PCM capabilities, slot offsets, register addresses, bit positions, masks, ranges, and helper macros consumed by `ab8500-codec.c`. It is the local hardware contract for the AB8500 audio bank.

## Important APIs/data structures
The header does not declare functions or structs. Its important API is macro-based: `AB8500_SUPPORTED_RATE`, `AB8500_SUPPORTED_FMT`, `AB8500_AD_DATA0_OFFSET`, `AB8500_DA_DATA0_OFFSET`, the contiguous audio-bank register definitions from `AB8500_POWERUP` through `AB8500_AUDREV`, and helpers such as `AB8500_ADSLOTSEL(slot)`, `AB8500_MASK_SLOT(slot)`, and `AB8500_ADSLOTSELX_AD_OUT_TO_SLOT(out, slot)`.

It also centralizes min/max values used by ALSA controls, including analog/digital gain ranges, ANC FIR/IIR coefficient counts and ranges, sidetone coefficient limits, burst FIFO fields, PWM duty-cycle maximums, and DAI format bit definitions.

## Control flow
There is no runtime control flow in this file. Compile-time control flow comes from macro expansion in the codec driver: DAPM controls use register/bit macros, TDM slot mapping uses slot helper macros, DAI format code writes `DIGIFCONF*` fields, and mixer controls use the range constants for validation and TLV-style control construction.

## Dependencies
The macros assume ALSA PCM constants such as `SNDRV_PCM_RATE_48000` and `SNDRV_PCM_FMTBIT_S16_LE` are visible before use. The header is tightly coupled to `ab8500-codec.c` and the AB8500 audio-bank hardware layout documented by ST-Ericsson.

## Integration points
`ab8500-codec.c` includes this header for every AB8500 register access. Machine-level behavior indirectly depends on these values because DAI format, DAPM routes, mixer controls, ANC/sidetone controls, and slot maps all use these symbolic names. The contiguous `FIRST_REG`/`LAST_REG` values describe the codec register span for code that needs cache or iteration boundaries.

## Risks
Incorrect bit definitions can cause broad hardware misprogramming while still compiling cleanly. The file includes duplicate-comment artifacts and has dense related fields split across many registers, so mechanical edits should be reviewed against the data sheet. Slot helpers mix even/odd nibbles and shifted AD/DA data offsets; changes here affect both capture and playback routing. Supported rate/format macros constrain the visible ALSA interface and must stay consistent with DAI code.

## Test/build signals
The main build signal is successful compilation of `ab8500-codec.c` with this header. Functional signals include valid `amixer` ranges for ANC, sidetone, gain, PWM, and burst FIFO controls, correct DAI format/TDM programming during stream startup, and absence of register-access errors while exercising AB8500 DAPM paths. Static review should compare register numbers and bit positions against the AB8500 audio-bank specification.
