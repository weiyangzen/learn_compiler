# Research: sources/linux/drivers/media/i2c/adv7393_regs.h

## Purpose
`adv7393_regs.h` defines register offsets, default values, bit masks, and control ranges for the ADV7393 analog video encoder driver.

## Important APIs/data structures
The header defines `struct adv7393_std_info`, which pairs hardware standard bits and FSC values with V4L2 standard IDs. It provides offsets for power, mode select, mode 0, DAC123 output level, soft reset, HD mode registers, SD mode registers, SD timing, FSC, CGMS/WSS, hue, and brightness/WSS.

Important masks include input-mode selection, test pattern and YUV/RGB selection, SD brightness/WSS fields, soft reset, HD output and standard mode fields, SD standard/filter fields, SD mode 2 options, HD mode 6 options, and V4L2 brightness/hue/gain min/max/default values.

## Control flow
There is no executable control flow. The constants are consumed by `adv7393.c` in initialization, standard selection, output selection, and control callbacks.

## Dependencies
The header relies on `v4l2_std_id` being available from including code. It is specific to ADV7393 register semantics and intentionally mirrors many ADV7343 concepts with chip-specific offsets and defaults.

## Integration points
`adv7393.c` includes this file directly. The initialization table uses the defaults; `adv7393_setstd()` uses the SD standard, input-mode, FSC, and pedestal definitions; `adv7393_setoutput()` uses DAC power and output-selection definitions.

## Risks
Small mask/default differences from ADV7343 are significant; copying changes between headers can break ADV7393 output levels or pedestal behavior. The HD-mode definitions are available but not broadly exercised by the current driver, so changes may have limited runtime coverage.

## Test/build signals
Build signal is successful compilation of `adv7393.c`. Runtime confirmation comes from correct standard color encoding, pedestal behavior on NTSC-like output, DAC routing, and proper control range mapping.
