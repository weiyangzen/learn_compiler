# Research: sources/linux/drivers/net/ieee802154/Makefile

## Purpose

This Makefile maps IEEE 802.15.4 Kconfig symbols to the driver object files built for this directory.

## Important APIs/Data Structures

- `obj-$(CONFIG_...) += name.o` is the kernel build pattern used for optional built-in or module objects.
- Entries map symbols to object files: `fakelb.o`, `at86rf230.o`, `mrf24j40.o`, `cc2520.o`, `atusb.o`, `adf7242.o`, `ca8210.o`, `mcr20a.o`, and `mac802154_hwsim.o`.

## Control Flow

- Kbuild evaluates each `CONFIG_IEEE802154_*` symbol.
- If a symbol is built-in, the corresponding object is included in the built-in driver set.
- If a symbol is modular, the object becomes part of the generated module.
- If a symbol is disabled, the object is omitted.

## Dependencies

- The Kconfig file in the same directory defines the `CONFIG_IEEE802154_*` symbols.
- Each listed `.o` file must correspond to a source file in this driver directory.
- The broader kernel build system supplies the `obj-y`/`obj-m` expansion semantics.

## Integration Points

- This file is the build bridge from configuration choices to compiled IEEE 802.15.4 radio and simulator drivers.
- It integrates the listed drivers with the mac802154/cfg802154 stack only by compiling them; runtime registration happens inside each C file.

## Risks

- A symbol/object mismatch would produce missing driver builds or build failures.
- Adding a Kconfig option without updating this file would make the option ineffective.
- Adding an object here without a matching Kconfig symbol or source file would break build consistency.

## Test/Build Signals

- Build signal: enabling `CONFIG_IEEE802154_AT86RF230`, `CONFIG_IEEE802154_ATUSB`, or `CONFIG_IEEE802154_ADF7242` should compile `at86rf230.o`, `atusb.o`, or `adf7242.o` respectively.
- Negative signal: disabling a symbol should remove its object from the build.
- Maintenance signal: the object list should stay synchronized with the driver symbols declared in Kconfig.
