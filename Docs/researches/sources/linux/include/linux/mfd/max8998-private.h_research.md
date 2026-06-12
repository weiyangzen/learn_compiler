# Research: sources/linux/include/linux/mfd/max8998-private.h

## Purpose
This private header defines internal MAX8998/LP3974/LP3979 register IDs, IRQ IDs and masks, variant IDs, the shared device structure, and low-level register/IRQ helper prototypes for MAX8998 MFD code.

## Important APIs/Data Structures
The anonymous register enum covers IRQ, status, charger, active-discharge, on/off, BUCK, LDO, backup charger, and low-battery configuration registers. IRQ IDs run from DC input and power-on events through RTC alarms, charger faults, and low-battery events. `struct max8998_dev` stores platform data, I2C clients, IO and IRQ locks, IRQ-domain metadata, IRQ mask caches, variant type, and wakeup flag. Public internal helpers include `max8998_irq_init()`, `max8998_irq_exit()`, `max8998_irq_resume()`, and read/write/bulk/update register helpers.

## Control Flow
The core creates the `max8998_dev`, initializes IRQ masks across `MAX8998_NUM_IRQ_REGS`, registers an IRQ domain, and services interrupts by using the IRQ mask constants. Child drivers use the register helper functions against the PMIC or RTC I2C client.

## Dependencies
The header references `struct max8998_platform_data` from `max8998.h`, `struct i2c_client`, `struct device`, `struct mutex`, `u8`, and `struct irq_domain`. These are supplied by standard kernel headers included by the implementation files.

## Integration Points
Regulator and charger drivers rely on register IDs for voltage and charger control. RTC support relies on the RTC I2C client and RTC-related IRQ IDs. IRQ integration uses the mask arrays and IRQ-domain pointer. Variant-specific handling branches on `TYPE_MAX8998`, `TYPE_LP3974`, or `TYPE_LP3979`.

## Risks
The register enum uses sequential values rather than explicit datasheet offsets, so users must match the implementation's register table semantics. IRQ mask arrays have fixed size `MAX8998_NUM_IRQ_REGS`; expanding IRQ groups requires coordinated changes. Variant handling is shared, so LP3974/LP3979 behavior can regress if treated as plain MAX8998.

## Test/Build Signals
Build signals include successful compilation of MAX8998 MFD, IRQ, regulator, charger, and RTC code. Runtime signals include IRQ initialization and resume working, correct interrupt masking/unmasking across four IRQ registers, successful register update helpers, and variant-specific features such as LP3974 RTC delay or LP3979 AVS behavior remaining intact.
