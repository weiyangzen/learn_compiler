# Research: sources/linux/drivers/auxdisplay/Makefile

## Purpose

This Makefile selects which auxiliary-display driver objects and helper cores are built from the Kconfig symbols defined in `drivers/auxdisplay/Kconfig`.

## Important APIs And Data Structures

- `obj-$(CONFIG_ARM_CHARLCD) += arm-charlcd.o` is the rule directly tied to the listed source subset.
- Additional mappings build helper cores and peer drivers such as `charlcd.o`, `hd44780_common.o`, `hd44780.o`, `lcd2s.o`, `ht16k33.o`, and `seg-led-gpio.o`.

## Control Flow

There is no runtime control flow. This is a build-time composition file.

## Dependencies

- Every rule depends on its corresponding `CONFIG_*` symbol from `drivers/auxdisplay/Kconfig`.
- `arm-charlcd.o` stands alone, while other drivers may depend on helper objects like `charlcd.o` or `hd44780_common.o`.

## Integration Points

- This file is the link between Kconfig selections and compiled objects for the auxdisplay subsystem.
- It shows that `arm-charlcd.c` is built as its own object rather than through the generic `charlcd` core.

## Risks

- A build-rule mismatch here would silently drop a driver even when Kconfig enables it.
- Because helper cores and concrete drivers coexist in the same Makefile, renames or dependency refactors must keep object relationships synchronized with Kconfig expectations.

## Test/Build Signals

- The main signal is successful compilation with `CONFIG_ARM_CHARLCD=y` or `m`.
- Broader build coverage across helper-core users is useful to detect accidental object dependency changes.
