# Research: sources/linux/drivers/pinctrl/pinctrl-da9062.c

## Purpose
This driver exposes Dialog DA9062 PMIC GPIO support through gpiolib and selected pin configuration operations. Despite the filename and module description, full pinctrl/pinmux alternate-mode support is marked as a TODO; the implemented interface is GPIO-centric.

## Important APIs/Data Structures
- `struct da9062_pctl` stores the parent DA9062 MFD pointer, gpiochip, and cached output pin mode per GPIO.
- Mode constants distinguish alternate, input, output open-drain, and output push-pull encodings.
- `reference_gc` provides the gpiochip operation template for five GPIOs.
- Helpers `da9062_pctl_get_pin_mode()` and `da9062_pctl_set_pin_mode()` read/write packed mode nibbles in DA9062 GPIO control registers.

## Control Flow
`da9062_pctl_probe()` mirrors the parent firmware node, allocates state, obtains parent MFD drvdata, exits quietly if the parent lacks `gpio-controller`, initializes cached pin output modes to push-pull, copies the gpiochip template, labels it, and registers it. GPIO get chooses either status or output latch registers based on current pin mode. Direction input sets GPI mode and writes active-low/high type. Direction output restores the cached output mode and then writes the requested output level. `set_config` handles bias disable, pull-down, pull-up, open-drain, and push-pull subject to hardware mode restrictions. `to_irq` maps GPIO offsets through the parent regmap IRQ chip.

## Dependencies
- Parent DA9062 MFD driver must provide `struct da9062`, regmap, and optional regmap IRQ data.
- Uses platform driver, device properties, gpio descriptors, gpiochip, regmap, and pinconf generic parameter IDs.
- Compatible string is `dlg,da9062-gpio`; module alias is `platform:da9062-gpio`.

## Integration Points
- Registers as a child platform driver of the DA9062 MFD.
- Provides five sleeping GPIO lines to gpiolib only when the parent declares `gpio-controller`.
- Uses DA9062 regmap IRQs to translate GPIO lines to Linux IRQs.
- Pin configuration enters via `gpio_chip.set_config`, not a registered pinctrl device.

## Risks
- Alternate mode is not exposed through pinctrl; GPIO operations on alternate pins return `-ENOTSUPP`.
- Pull-down is only valid in GPI mode, and pull-up is only valid in open-drain output mode.
- Output direction depends on cached `pin_config`; failed or external mode changes could desynchronize cache from hardware.
- Probe returns success without registering GPIOs if the parent lacks `gpio-controller`, which may surprise callers expecting a hard failure.

## Test/Build Signals
- Build requires DA9062 MFD/register headers, regmap, GPIO, and pinconf parameter definitions.
- Runtime validation should cover GPIO get/set/direction, active-low input type programming, open-drain/push-pull config, bias restrictions, IRQ mapping, and behavior when `gpio-controller` is absent.
