# Research: sources/linux/drivers/gpio/gpio-amd-fch.c

## Purpose
This platform driver exposes AMD G-series FCH GPIO registers as a GPIO controller. It uses fixed MMIO addresses and platform data to determine the GPIO range.

## Important APIs/Data Structures
- `struct amd_fch_gpio_priv` stores the `gpio_chip`, spinlock, MMIO base, and platform data.
- Register flag macros define direction, write, and read bits inside each GPIO register.
- `amd_fch_gpio_pdata` supplies `gpio_num`, `gpio_base`, and per-pin validity through platform data.

## Control Flow
`amd_fch_gpio_probe()` validates platform data, allocates state, initializes the chip callbacks, maps the fixed FCH GPIO MMIO resource, initializes locking, and registers the chip. Direction, get, set, and request callbacks compute per-line register addresses and update bitfields under the spinlock.

## Dependencies
The driver depends on platform devices, platform data from `<linux/platform_data/gpio/gpio-amd-fch.h>`, fixed MMIO mapping, gpiolib, and spinlocks.

## Integration Points
It is built by `CONFIG_GPIO_AMD_FCH` and binds through platform alias `AMD_FCH_GPIO_DRIVER_NAME`. Board/platform code is responsible for creating the device and supplying valid data.

## Risks
The MMIO base is fixed, so resource conflicts or wrong platform data can target unrelated registers. Request validation must prevent use of unsupported pins. Direction/value bits share a register, making read-modify-write locking important.

## Test/Build Signals
Build checks the platform data header and gpiolib callbacks. Runtime probe requires non-null platform data, successful MMIO mapping, and GPIO registration for the configured pin count.
