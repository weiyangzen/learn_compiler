# Research: sources/linux/drivers/mfd/atc260x-core.c

## Purpose
Provides the bus-independent core for Actions Semi ATC2603C/ATC2609A PMICs. It selects variant regmap/IRQ/cell data, initializes the interrupt block, identifies chip revision, and registers regulator, power-controller, and onkey children.

## Important APIs/Data Structures
- `struct atc260x_init_regs` records variant-specific reset, interrupt-mask, and pad-enable registers.
- Custom `regmap_lock_mutex()`/`regmap_unlock_mutex()` support late shutdown paths where IRQs may be disabled.
- Variant regmap configs use 8-bit registers and 16-bit values with no cache.
- `atc260x_match_device()` fills variant fields and custom regmap locking.
- `atc260x_device_probe()` performs hardware init, revision decoding, regmap IRQ registration, and MFD child creation.

## Control Flow
Bus glue calls `atc260x_match_device()` before creating the regmap. The core determines variant from OF match data, copies the matching regmap config, installs lock callbacks, and records IRQ/cell metadata. Probe requires an IRQ, resets and unmasks the interrupt pad logic, reads a revision register, derives revision letter from the encoded bitfield, adds a regmap IRQ chip, and registers children with the IRQ domain.

## Dependencies
Depends on OF match data, regmap/regmap-irq, MFD core, mutex locking, and ATC260x public header definitions.

## Integration Points
`atc260x-i2c.c` supplies the I2C regmap and IRQ. Child regulator, power-controller, and onkey drivers use the parent regmap and regmap IRQ domain.

## Risks
No IRQ means probe fails, unlike some PMIC cores that support regulator-only mode. The custom regmap locking relies on `mutex_trylock()` during shutdown with interrupts disabled and can skip true serialization under extreme conditions. Revision decoding assumes a valid one-hot-ish revision encoding under `ATC260X_CHIP_REV_MAX`.

## Test/Build Signals
Build with ATC260x core and I2C bus support. Runtime checks include both compatibles, revision logging, interrupt delivery to onkey, child creation, and power-off/shutdown register access.
