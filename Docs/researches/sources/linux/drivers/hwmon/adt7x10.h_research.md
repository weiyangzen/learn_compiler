# Research: sources/linux/drivers/hwmon/adt7x10.h

## Purpose
Defines the shared interface between ADT7x10 transport drivers and the common hwmon core. It provides logical register numbers, the common probe prototype, and shared PM operations.

## Important APIs/data structures
- Logical register macros: `ADT7X10_TEMPERATURE`, `ADT7X10_STATUS`, `ADT7X10_CONFIG`, `ADT7X10_T_ALARM_HIGH`, `ADT7X10_T_ALARM_LOW`, `ADT7X10_T_CRIT`, `ADT7X10_T_HYST`, and `ADT7X10_ID`.
- Forward declaration `struct device`.
- `adt7x10_probe(struct device *dev, const char *name, int irq, struct regmap *regmap)`: common probe entry point implemented in `adt7x10.c`.
- `extern const struct dev_pm_ops adt7x10_dev_pm_ops`: common suspend/resume operations used by transport drivers.

## Control flow
- Transport files include this header, create a transport-specific regmap, and call `adt7x10_probe()` with device metadata and IRQ.
- Transport driver structs reference `adt7x10_dev_pm_ops` in their `.driver.pm` field so suspend/resume routes into the common core.
- The logical register numbers are consumed by both the common core and transport-specific regmap callbacks; SPI transport maps them through a table while I2C uses the values directly.

## Dependencies
- Includes `linux/types.h` and `linux/pm.h`.
- The probe prototype takes `struct regmap *` but this header relies on an external declaration from included kernel headers or including source context.
- Used by `adt7x10.c`, `adt7410.c`, and `adt7310.c`.

## Integration points
- This header is the contract that keeps I2C and SPI wrappers small and leaves hwmon behavior in one common implementation.
- Logical register constants define the common namespace that transport regmap callbacks must honor.
- PM ops exported here let wrappers share power-management behavior without duplicating code.

## Risks
- Changing logical register values would break transport mappings and common-core register access at the same time.
- The header does not include `linux/regmap.h` or forward-declare `struct regmap`; compile success depends on current include ordering in users.
- The interface is intentionally narrow; any future transport-specific behavior must be added carefully without leaking bus details into common code.

## Test/build signals
- Build signal is successful compilation of `adt7x10.c`, `adt7410.c`, and `adt7310.c` with this header.
- Runtime signal is indirect: both I2C and SPI transport probes must successfully call the shared common probe and use shared PM ops.
- No standalone tests apply because the file contains declarations and register constants only.
