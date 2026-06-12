# Research: sources/linux/drivers/input/keyboard/mpr121_touchkey.c

## Purpose
I2C touch-key driver for the Freescale/NXP MPR121 capacitive controller. It configures electrodes and reports touch/release changes as Linux keys.

## Important APIs and Data Structures
`struct mpr121_touchkey` stores I2C client, input device, cached touch status, key count, and up to 12 keycodes. `init_reg_table` contains baseline filter and auto-config register writes. Register macros define touch status, thresholds, analog/filter configuration, electrode configuration, and auto-configuration registers.

## Control Flow
Probe enables and reads the `vdd` regulator voltage, reads `linux,keycodes`, allocates input, sets capabilities, initializes hardware registers/thresholds/autoconfig, then chooses threaded IRQ or input polling based on `poll-interval`. Reporting reads two status registers, masks 12 touch bits, diffs against cached status, emits `MSC_SCAN` and key events for changed electrodes, and syncs. Suspend disables electrodes; resume re-enables them.

## Dependencies
Depends on I2C SMBus byte operations, regulator consumer APIs, firmware properties, input polling or IRQ support, and optional OF compatible `fsl,mpr121-touchkey`.

## Integration Points
I2C driver named `mpr121`; firmware supplies keycodes, optional autorepeat, and optional polling interval.

## Risks
The threshold initialization loop iterates through `<= MPR121_MAX_KEY_COUNT`, programming one pair beyond 12 electrodes. Resume writes keycount without the quick-charge bit used during init. Both IRQ and polling are rejected if neither is configured.

## Test and Build Signals
Validate regulator voltage-derived autoconfig, keycount bounds, interrupt and polling modes, changed-bit reporting, and electrode disable/enable during suspend/resume.
