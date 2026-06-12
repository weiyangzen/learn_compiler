# Research: sources/linux/arch/arm/common/scoop.c

## Purpose
Provides common support for Sharp SCOOP companion chips used on older handheld ARM systems. It handles reset/init sequencing, simple GPIO exposure, suspend/resume register preservation, and registration as the `"sharp-scoop"` platform driver.

## Important APIs/data structures
- `struct scoop_dev`: per-device state with MMIO base, GPIO chip, spinlock, suspend masks, and cached GPIO power register.
- Exported globals/functions: `platform_scoop_config`, `reset_scoop()`, `read_scoop_reg()`, `write_scoop_reg()`.
- GPIO callbacks: `scoop_gpio_set()`, `scoop_gpio_get()`, `scoop_gpio_direction_input()`, `scoop_gpio_direction_output()`.
- Driver hooks: `scoop_probe()`, `scoop_remove()`, `scoop_suspend()`, `scoop_resume()`.

## Control flow
Probe allocates `scoop_dev`, maps the resource, resets hardware, programs initial control/GPIO direction/output registers from platform data, optionally registers a 12-line GPIO chip, and stores suspend masks for later use. GPIO operations serialize register updates under `scoop_lock` and use `SCOOP_GPWR`/`SCOOP_GPCR` state to drive pins. Suspend caches register state and applies platform-provided clear/set masks; resume restores registers and revalidates hardware state with `check_scoop_reg()`. Remove unregisters the GPIO chip and releases mappings/allocation.

## Dependencies
Depends on `asm/hardware/scoop.h` register definitions, platform data supplied by board code, Linux GPIO and platform-device frameworks, and MMIO helpers from `linux/io.h`.

## Integration points
Board support code consumes the exported `platform_scoop_config` link structure and the direct register helper functions. The platform driver integrates the chip with generic GPIO users and older Sharp machine support.

## Risks
This code assumes non-modular board-era integration and trusts platform data for GPIO numbering and register defaults. Register writes are very hardware-specific, and suspend masks can easily break wakeup or power rails if wrong. Error handling is conventional but probe still prints a raw physical/virtual mapping line with `printk`, which reflects its age.

## Test/build signals
Build-time signal is the unconditional `subsys_initcall(scoop_init)`. Runtime indicators are successful GPIO registration and the `printk` announcing the discovered SCOOP device. Suspend/resume paths are only validated on actual platform usage.
