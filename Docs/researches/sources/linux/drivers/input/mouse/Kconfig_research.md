# Research: sources/linux/drivers/input/mouse/Kconfig

## Purpose
Kconfig menu for Linux mouse and touchpad input drivers. It controls visibility and dependency selection for PS/2, serial, USB, I2C, GPIO, platform, and legacy mouse drivers.

## Important APIs/Data Structures
The top-level `menuconfig INPUT_MOUSE` gates all entries. Symbols include `MOUSE_PS2` plus protocol extensions (`ALPS`, `BYD`, `LOGIPS2PP`, `SYNAPTICS`, `ELANTECH`, etc.), transport helpers (`MOUSE_PS2_SMBUS`), and independent drivers such as `MOUSE_SERIAL`, `MOUSE_APPLETOUCH`, `MOUSE_BCM5974`, `MOUSE_CYAPA`, `MOUSE_ELAN_I2C`, `MOUSE_GPIO`, `MOUSE_MAPLE`, `MOUSE_SYNAPTICS_I2C`, and `MOUSE_SYNAPTICS_USB`.

## Control Flow
Kconfig evaluation starts with `INPUT_MOUSE`; if enabled, each config item contributes prompts, defaults, dependencies, selects, and help text. PS/2 subprotocols mostly depend on `MOUSE_PS2` and default to `y` for broad hardware compatibility. USB/I2C/platform options depend on their buses or architectures and build as modules when declared `tristate`.

## Dependencies
Dependencies pull in `SERIO`, `SERIO_LIBPS2`, architecture-specific serio controllers, `I2C`, `USB`, `CRC_ITU_T`, `GPIOLIB`, `MAPLE`, `AMIGA`, `ATARI`, `ARCH_ACORN`, `HYPERVISOR_GUEST`, and DMI/X86 constraints where needed.

## Integration Points
This file feeds kernel configuration, Makefile object inclusion, module availability, and user-visible config help. It also points users to documentation files for device-specific behavior.

## Risks
Default-y PS/2 extensions increase build surface. Dependency expressions such as `I2C=y || I2C=MOUSE_PS2` are subtle and affect built-in/module combinations. Help text contains old URLs and may not reflect current userspace.

## Test/Build Signals
Validation is `menuconfig` visibility, `olddefconfig` behavior, allmodconfig/allnoconfig builds, and ensuring selected symbols match Makefile targets and bus dependencies.
