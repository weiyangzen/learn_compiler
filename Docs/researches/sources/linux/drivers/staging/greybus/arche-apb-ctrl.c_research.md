# Research: sources/linux/drivers/staging/greybus/arche-apb-ctrl.c

## Purpose
`arche-apb-ctrl.c` controls Arche AP Bridge power, reset, regulator, clock-enable, and firmware-flashing states. It is the child APB controller paired with the parent Arche platform driver.

## Important APIs/data structures
- `struct arche_apb_ctrl_drvdata` stores reset/boot-ret/power GPIOs, wake GPIOs, regulators, clock enable, pinctrl state, SPI enable state, and `enum arche_platform_state`.
- Exports operational functions through `arche_platform.h`: `apb_ctrl_coldboot()`, `apb_ctrl_fw_flashing()`, `apb_ctrl_standby_boot()`, and `apb_ctrl_poweroff()`.
- Provides a `state` sysfs attribute accepting `off`, `active`, `standby`, and `fw_flashing`.
- Registers a platform driver matching `"usbffff,2"`.

## Control flow
Probe allocates driver data, fetches firmware-described GPIO/regulator/pinctrl resources, initializes state to off, honors `arche,init-disable`, and creates sysfs state. State transitions route through `coldboot_seq()`, `fw_flashing_seq()`, `standby_boot_seq()`, and `poweroff_seq()`. Remove and shutdown remove sysfs state and power off the APB.

## Dependencies
Depends on platform device, GPIO descriptor, regulator, pinctrl, property, delay, PM, and module APIs. It is registered by `arche-platform.c` via `arche_apb_init()`/`arche_apb_exit()`.

## Integration points
The parent Arche platform driver iterates child devices and calls the exported APB control functions during SVC coldboot, poweroff, suspend/resume, and wake-detect handling. Userspace can force APB state transitions through the child device `state` sysfs file.

## Risks
Some optional resources are treated inconsistently: regulators may be missing, but `fw_flashing_seq()` calls `regulator_enable()` without the `IS_ERR()` guards used elsewhere. SPI enable handling uses the same `apb->spi_en` field both as a capability/pointer and as a devm-acquired GPIO, making state transitions delicate. Suspend/resume are placeholders.

## Test/build signals
Build signals include successful link into `gb-arche.o`. Runtime signals include sysfs `state`, `"Device registered successfully"`, regulator/GPIO request diagnostics, and observable APB reset/power line sequencing.
