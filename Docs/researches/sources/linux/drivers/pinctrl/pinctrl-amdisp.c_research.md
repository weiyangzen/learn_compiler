# Research: sources/linux/drivers/pinctrl/pinctrl-amdisp.c

## Purpose

`pinctrl-amdisp.c` implements a small AMD ISP display-related pinctrl/GPIO driver. It exposes three output-only GPIO lines backed by three MMIO offsets and minimal pinctrl group metadata.

## Important APIs and Data Structures

- `gpio_offset[]` maps logical GPIOs 0, 1, and 2 to register offsets `0x0`, `0x4`, and `0x50`.
- `struct amdisp_pinctrl_data` points to pin, function, and group tables from `pinctrl-amdisp.h`.
- `struct amdisp_pinctrl` stores device state, pinctrl descriptor, GPIO range, gpiochip, MMIO base, and a raw spinlock.
- `amdisp_pinctrl_ops` implements group count/name/pin lookup.
- GPIO callbacks expose output-only direction, read bit 4, and write bit 4.

## Control Flow

Probe allocates driver state, forces `pdev->dev.init_name` to `DRV_NAME`, maps the first memory resource, fills a pinctrl descriptor from the static AMDISP tables, registers and enables pinctrl, then registers the gpiochip and pin range. GPIO reads and writes lock `pctrl->lock`, read the mapped register for the GPIO offset, and test or update `BIT(GPIO_CONTROL_PIN)`.

## Dependencies

The file depends on platform resources, devm MMIO mapping, gpiolib, pinctrl registration, pinctrl GPIO ranges, raw spinlocks, and static table definitions in `pinctrl-amdisp.h`.

## Integration Points

It binds as platform driver `amdisp-pinctrl` through `MODULE_ALIAS("platform:amdisp-pinctrl")`. It registers both a pinctrl provider and a GPIO provider with names `gpio0` through `gpio2`.

## Risks

- `raw_spinlock_t lock` is never initialized in probe before use.
- The driver exposes no pinmux ops despite defining function/group metadata in the header.
- Input direction is unsupported and all lines report output direction.
- Probe mutates `pdev->dev.init_name`, which is unusual after platform-device creation.

## Test/Build Signals

Build signals are successful compilation with platform, gpio, and pinctrl support. Runtime signals are successful probe from an `amdisp-pinctrl` platform device, three GPIOs visible through gpiolib, and bit 4 changing at the expected MMIO offsets when GPIO values are set.
