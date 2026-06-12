# Research: sources/linux/drivers/media/i2c/adv7183_regs.h

## Purpose
`adv7183_regs.h` defines symbolic register offsets for the ADV7183 analog video decoder. It is a local register map used by `adv7183.c` to make initialization, status logging, standard selection, and control programming readable.

## Important APIs/data structures
The file contains only preprocessor definitions guarded by `_ADV7183_REGS_H_`. Important groups include input/output control registers, autodetect and status registers, picture controls, clamp/filter/gain controls, sync/window controls, VBI/WSS/CGMS/closed-caption registers, saturation/offset controls, and drive/interface registers.

## Control flow
There is no executable control flow. The constants are consumed by driver code when building I2C register writes and reads. For example, `ADV7183_IN_CTRL`, `ADV7183_STATUS_1`, and `ADV7183_OUT_CTRL` drive routing and standard detection, while `ADV7183_BRIGHTNESS`, `ADV7183_CONTRAST`, `ADV7183_SD_SATURATION_CB`, and `ADV7183_SD_SATURATION_CR` support V4L2 controls.

## Dependencies
The header has no includes and depends only on the C preprocessor. It is coupled to `adv7183.c` and to the ADV7183 hardware datasheet layout.

## Integration points
The direct integration point is inclusion by `adv7183.c`. The symbols provide stable names for register offsets used in the driver's init table, log-status output, debug register access, and control paths.

## Risks
Incorrect offsets here would silently redirect I2C accesses to the wrong hardware registers. Because many names are used only for diagnostics, build success does not prove semantic correctness. The header intentionally does not define bit masks, so bit-level meanings remain embedded in `adv7183.c`.

## Test/build signals
Build signal is successful compilation of `adv7183.c`. Runtime signal is indirect: expected register dumps from `log_status()`, working video standard selection, and correct response of brightness/contrast/saturation/hue controls.
