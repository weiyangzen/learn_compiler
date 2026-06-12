# Research: sources/linux/drivers/input/misc/twl4030-pwrbutton.c

## Purpose
Power-button driver for TI TWL4030/TWL6030 PMIC families. It reads PM_MASTER status on interrupt and reports `KEY_POWER`.

## Important APIs/Data Structures
`struct twl_pwrbutton_chipdata` carries status register offset and whether manual TWL6030 IRQ unmask/mask is needed. Chip data is selected by OF compatible. `PWR_PWRON_IRQ` is the reported key-state bit.

## Control Flow
Probe gets matched chip data, allocates input, requests a threaded both-edge IRQ, registers input, optionally unmasks TWL6030 interrupts, and enables wakeup. The IRQ reads the chip-specific status register using `twl_i2c_read_u8()`, reports `KEY_POWER` when bit 0 is set, calls `pm_wakeup_event()`, and syncs. Remove masks TWL6030 interrupts when needed.

## Dependencies
Depends on TWL MFD APIs, OF compatibles `ti,twl4030-pwrbutton` and `ti,twl6030-pwrbutton`, platform IRQ, and input core.

## Integration Points
Runs as a TWL child. It bridges PMIC status and the input subsystem, and for TWL6030 controls interrupt mask registers directly.

## Risks
Probe reads `platform_get_irq()` at declaration and does not explicitly handle negative values before requesting. I2C read failures only log and still return `IRQ_HANDLED`. Manual IRQ unmask failures after input registration fail probe late.

## Test/Build Signals
Build requires TWL headers. Runtime checks are status-bit polarity, TWL6030 mask/unmask behavior, input events on both edges, and wakeup behavior.
