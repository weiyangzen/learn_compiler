# Research: sources/linux/sound/soc/fsl/fsl_esai.h

## Purpose

`fsl_esai.h` is the private register-definition header for the Freescale/NXP ESAI DAI driver. It enumerates ESAI register offsets, bit masks, field encoders, slot-mask helpers, GPIO/pin reset controls, and clock source/divider identifiers used by `fsl_esai.c`.

## Important APIs/Data Structures

- Register macros cover TX/RX data, control/status, FIFO control/status, serial audio interface status/control, transmit/receive control, clock control, slot mask registers, and port C direction/control.
- `REG_ESAI_x*()` helper macros select TX or RX register offsets using a boolean direction.
- FIFO helpers encode watermarks, word alignment, TX/RX FIFO enable masks, FIFO reset, and FIFO enable.
- Control helpers encode word size, mode, slot enables, exception interrupts, personal reset, frame sync behavior, alignment, clock polarity, provider/consumer fields, and clock divider fields.
- Slot-mask macros split a 32-bit slot mask into A and B halves.
- Clock IDs define HCKT/HCKR source selection and divider IDs.

## Control Flow

There is no runtime control flow in this header. The C driver uses these macros to build ordered register writes during DAI format setup, sysclk setup, hardware params, trigger start/stop, reset recovery, regmap default setup, and runtime PM restore.

## Dependencies

The header depends on standard kernel integer and bit macro availability from includers. It is tightly coupled to the ESAI hardware register layout and to ALSA DAI clock and slot semantics implemented in `fsl_esai.c`.

## Integration Points

`fsl_esai.c` includes this header for every regmap access and for DAI constants passed from machine drivers, such as `ESAI_HCKT_FSYS`, `ESAI_HCKT_EXTAL`, `ESAI_HCKR_FSYS`, and `ESAI_HCKR_EXTAL`. DMA setup uses ETDR/ERDR offsets, reset/setup uses PRRC/PCRC, and stream control uses TCR/RCR/TCCR/RCCR plus TSMA/TSMB/RSMA/RSMB.

## Risks

Several field encoders assume caller-provided values are in hardware ranges, such as slot count, PM/FP dividers, word sizes, and enabled pin counts. TX and RX fields sometimes share macro names but differ in valid width, so direction selection must be correct. Slot masks are split across two registers; wrong mask handling can silently route channels incorrectly. Clock source IDs are ABI-like constants for machine-driver calls.

## Test/Build Signals

Compile signals include successful macro expansion in `fsl_esai.c` and no overflow warnings in field encoders. Runtime signals are indirect: register dumps should show expected FIFO, TCR/RCR, TCCR/RCCR, and slot-mask fields after DAI setup; sysclk calls should select the requested HCK source; and trigger start/stop should toggle slot enables and FIFO state as expected.
