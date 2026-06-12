# Research: sources/linux/drivers/auxdisplay/Kconfig

## Purpose

This Kconfig file defines the auxiliary-display subsystem menu and the configuration matrix for character LCDs, graphical LCDs, LED displays, and related helper cores in `drivers/auxdisplay`.

## Important APIs And Data Structures

- `menuconfig AUXDISPLAY` gates the entire subsystem.
- Core reusable symbols include `CHARLCD` and `HD44780_COMMON`.
- Device drivers and helpers in this file include `HD44780`, `LCD2S`, `PARPORT_PANEL`, `CFAG12864B`, `HT16K33`, `SEG_LED_GPIO`, `ARM_CHARLCD`, and many detailed subordinate tuning symbols for panel/LCD wiring.
- `config ARM_CHARLCD` is the directly relevant symbol for `arm-charlcd.c`; it depends on `ARM || COMPILE_TEST`.

## Control Flow

There is no runtime control flow. The file is a build-time feature matrix and documentation surface for auxiliary display drivers.

## Dependencies

- Depends on a wide range of subsystem prerequisites such as `GPIOLIB`, `I2C`, `PARPORT`, `SPI`, `OF`, `FB`, and architecture-specific conditions depending on the selected display driver.
- `ARM_CHARLCD` specifically relies on ARM or compile-test coverage rather than a separate helper core.

## Integration Points

- Works with `drivers/auxdisplay/Makefile` to determine which objects are built.
- The fine-grained configuration items for parallel-panel displays show that this directory serves both platform-specific drivers and reusable LCD infrastructure.
- `ARM_CHARLCD` is the build gate for the platform driver implemented in `arm-charlcd.c`.

## Risks

- The file is large and option-dense; dependency mistakes can hide drivers or expose them in invalid configurations.
- Some options are deep subordinate knobs that only appear under particular profile choices, so refactoring must preserve prompt/depends-on relationships carefully.

## Test/Build Signals

- Build coverage should include `CONFIG_ARM_CHARLCD`, `CONFIG_CHARLCD`, and a few representative non-ARM auxdisplay drivers to catch Makefile/Kconfig mismatches.
- Kconfig validation is primarily whether symbols appear only under the right parent menus and prerequisite subsystems.
