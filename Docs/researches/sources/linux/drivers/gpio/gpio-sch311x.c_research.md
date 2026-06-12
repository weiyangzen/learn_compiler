# Research: sources/linux/drivers/gpio/gpio-sch311x.c

## Purpose
`gpio-sch311x.c` supports GPIO blocks on SMSC SCH3112, SCH3114, and SCH3116 Super-I/O chips. It detects the Super-I/O chip, creates a platform device with the runtime register base, and registers six 8-line GPIO blocks.

## Important APIs/data structures
`struct sch311x_gpio_block_def` describes each block's data register, eight per-line config registers, and legacy GPIO base. `struct sch311x_gpio_block` is the runtime state for one gpiochip. `struct sch311x_gpio_priv` contains six blocks. `struct sch311x_pdev_data` passes the runtime register base from detection to the platform driver.

## Control flow
Module init scans four possible Super-I/O config ports, enters config mode with a muxed region, checks the device ID, selects logical device A, reads the runtime base, registers the platform driver, and adds a platform device. Probe requests the six GPIO data-register ports, allocates private state, initializes each block's spinlock and gpiochip callbacks, sets legacy bases 10 through 60, and registers each block. Request/free claim the individual config register for a line and reject unavailable lines whose config register is zero. Direction and open-drain configuration modify per-line config registers; set/get operate on the block data register.

## Dependencies
The driver depends on x86-style I/O port access, Super-I/O configuration semantics, platform-device registration, gpiolib, pinconf parameters, and spinlocks.

## Integration points
The module creates its own platform device after hardware detection. It exposes six separate gpiochips with fixed bases, matching the GP1-GP6 block numbering. It supports `PIN_CONFIG_DRIVE_OPEN_DRAIN` and `PIN_CONFIG_DRIVE_PUSH_PULL`.

## Risks
Fixed legacy GPIO bases can conflict with other GPIO providers in mixed systems. Some line config registers are zero and must be treated as unavailable. Super-I/O config access must not collide with other drivers, hence `request_muxed_region()`. The detection code logs if logical device A is inactive but still proceeds if a base address exists.

## Test/build signals
Build checks require I/O port and platform support. Runtime signals include detection logs for SCH311x chips, platform device creation, six block registration messages, unavailable-line request rejection, per-line config-region ownership, direction get/set, data read/write, and open-drain/push-pull config changes.
