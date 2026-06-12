# Research: sources/linux/arch/arm/mach-s3c/gpio-core.h

## Purpose
Defines the internal Samsung GPIO bank representation and helper glue used by the gpiolib-backed implementation.

## Important APIs/Data Structures
- `struct samsung_gpio_pm` supplies suspend/resume save hooks.
- `struct samsung_gpio_chip` wraps `struct gpio_chip` with config callbacks, PM state, MMIO base, IRQ metadata, and lock state.
- `to_samsung_gpio()` converts from generic `gpio_chip` to the Samsung wrapper.
- `samsung_gpiolib_to_irq()` is declared for GPIO-to-IRQ conversion.
- Inline `samsung_gpiolib_getchip()` and optional `s3c_gpiolib_track()` expose bank lookup based on whether `CONFIG_S3C_GPIO_TRACK` is enabled.
- Locking wrappers `samsung_gpio_lock()` and `samsung_gpio_unlock()` centralize bank-level spinlocking.

## Control Flow
No standalone runtime flow exists. The header shapes how `gpio-samsung.c` stores bank descriptors, maps global pin numbers to banks, and protects bank register accesses.

## Dependencies
Depends on the machine-local GPIO numbering header and generic `linux/gpio/driver.h`.

## Integration Points
Internal to the Samsung GPIO subsystem, shared between `gpio-samsung.c` and any PM code that needs direct bank state access.

## Risks
This header defines the data layout underlying every Samsung GPIO operation. Mismatched assumptions about base numbering, bank lookup, or PM save slots would destabilize the whole subsystem.

## Test/Build Signals
Validation is indirect through successful GPIO registration, lookup, IRQ mapping, and suspend/resume save/restore in the implementation file.
