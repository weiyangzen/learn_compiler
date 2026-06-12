# Research: sources/linux/drivers/media/i2c/adv7343_regs.h

## Purpose
`adv7343_regs.h` provides the ADV7343 encoder register offsets, default values, bit masks, and V4L2 control ranges used by `adv7343.c`.

## Important APIs/data structures
The header defines `struct adv7343_std_info`, containing the hardware SD standard value, FSC value, and matching V4L2 standard ID. It also defines register offsets for power, mode select, mode 0, DAC output level, soft reset, HD mode registers, SD mode registers, FSC registers, CGMS/WSS, hue, and brightness/WSS.

Bit masks cover input mode selection, test pattern, YUV/RGB output selection, soft reset, HD output standard/sync/mode fields, SD standard and filter fields, SD mode 2 DAC/pedestal/pixel flags, HD mode 6 RGB/sync/DAC/gamma/filter flags, and brightness/hue/gain limits.

## Control flow
There is no executable flow. `adv7343.c` consumes these constants while initializing the chip, programming standards, selecting outputs, and applying controls.

## Dependencies
The header assumes `v4l2_std_id` is visible from including code. It is coupled to the ADV7343 hardware register map and to the driver's standard-selection table.

## Integration points
The file is included by `adv7343.c`. Its register defaults drive `adv7343_init_reg_val`, and its masks are used for read-modify-write logic in `adv7343_setstd()` and `adv7343_setoutput()`.

## Risks
Duplicated conceptual definitions with `adv7393_regs.h` can drift. Wrong default values or masks can produce analog output that appears present but has the wrong color subcarrier, DAC power, sync embedding, or pedestal behavior. Several HD-mode constants exist even though the driver mostly uses SD output paths.

## Test/build signals
Successful compilation of `adv7343.c` is the primary build signal. Hardware-level confirmation requires checking that supported standards produce correct color and sync on the selected analog output and that control ranges map correctly to visible changes.
