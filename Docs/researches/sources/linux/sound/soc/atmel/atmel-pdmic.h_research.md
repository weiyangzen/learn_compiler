# Research: sources/linux/sound/soc/atmel/atmel-pdmic.h

## Purpose
This header defines register offsets, masks, shifts, and field values for the Atmel PDMIC hardware used by `atmel-pdmic.c`.

## Important APIs and Data Structures
It exports macros for `PDMIC_CR`, `PDMIC_MR`, `PDMIC_CDR`, interrupt enable/disable/mask/status registers, `PDMIC_DSPR0`, `PDMIC_DSPR1`, and write-protect registers. Important fields include software reset, PDM enable, clock source, prescaler, overrun interrupt bit, filter bypasses, sample size, oversampling ratio, digital gain scale, shift, digital gain, and offset.

## Control Flow
The header has no executable flow. The driver uses these macros in regmap updates during startup, prepare, hw_params, trigger, component probe, control get/put, and overrun interrupt handling.

## Dependencies
It includes `<linux/bitops.h>` for `BIT()` and `GENMASK()`. It depends semantically on the PDMIC register layout.

## Integration Points
`atmel-pdmic.c` includes this header for every PDMIC register access. ALSA controls map directly to `DSPR0` and `DSPR1` fields, and DMA reads are based on `PDMIC_CDR`.

## Risks
Raw mask/shift macros require callers to shift signed and unsigned values correctly. The offset field is placed in the high half of `DSPR1`; incorrect sign or width handling would bias captured samples.

## Test and Build Signals
Build signals are successful macro resolution in `atmel-pdmic.c`. Runtime signals are correct PDM enable/disable, accurate format and OSR programming, working mic gain/offset controls, and overrun interrupt detection via `PDMIC_ISR_OVRE`.
