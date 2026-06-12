# Research: sources/linux/drivers/input/joystick/Kconfig

## Purpose

This Kconfig file defines the joystick and gamepad driver menu. It exposes protocol and hardware drivers across gameport, serio, parport, USB, I2C, SPI, platform, and architecture-specific devices.

## Important APIs/Data Structures

- `menuconfig INPUT_JOYSTICK` gates visibility of joystick/gamepad driver options but does not itself build code.
- Gameport-backed options such as `JOYSTICK_ANALOG`, `JOYSTICK_A3D`, `JOYSTICK_ADI`, and others select `GAMEPORT`.
- Other options depend on subsystems such as `IIO`, `I2C`, `SPI`, `PARPORT`, `USB_ARCH_HAS_HCD`, `MAPLE`, `AMIGA`, and `MACH_NINTENDO64`.
- Some options select helper subsystems, such as `INPUT_FF_MEMLESS`, `INPUT_SPARSEKMAP`, `SERIO`, `USB`, or MFD helpers.
- The file sources `drivers/input/joystick/iforce/Kconfig`.

## Control Flow

When `INPUT_JOYSTICK` is enabled, users can select individual joystick drivers. Each selected symbol is consumed by the joystick Makefile to compile an object or subdirectory. Dependency and select clauses ensure required bus or helper infrastructure is present. Force-feedback suboptions for xpad and PlayStation SPI pads only appear when their parent drivers are enabled.

## Dependencies

The file depends on global architecture, bus, and helper Kconfig symbols. It coordinates with `drivers/input/joystick/Makefile`, the gameport Kconfig/core, and force-feedback/misc helper code.

## Integration Points

This is the configuration entry point for joystick input drivers. It determines which drivers can register `input_dev` devices or gameport/serio/parport protocol handlers and which optional force-feedback or LED features are compiled.

## Risks

Because many entries use `select`, enabling a joystick driver can pull in lower-level subsystems such as `GAMEPORT` or `USB`. Some dependencies are subtle, such as avoiding a module-name conflict for `JOYSTICK_ADI` when `ADI=m`. Help text references documentation and module names; stale text can mislead users about required companion interfaces like evdev or joydev.

## Test/Build Signals

Build signals include selected `CONFIG_JOYSTICK_*` symbols causing the expected objects or modules to build. Configuration tests should cover representative buses: gameport (`JOYSTICK_A3D`), I2C (`JOYSTICK_SEESAW`), SPI (`JOYSTICK_PSXPAD_SPI`), USB (`JOYSTICK_XPAD`), and parport (`JOYSTICK_GAMECON`).
