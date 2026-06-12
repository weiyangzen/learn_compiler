# Research: sources/linux/drivers/net/dsa/qca/Makefile

## Purpose
This Makefile maps Qualcomm Atheros DSA Kconfig symbols to compiled objects and defines the composition of the QCA8K driver module.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_DSA_AR9331) += ar9331.o` builds the AR9331 driver.
- `obj-$(CONFIG_NET_DSA_QCA8K) += qca8k.o` declares the composite QCA8K object.
- `qca8k-y += qca8k-common.o qca8k-8xxx.o` forms the required QCA8K core.
- `qca8k-y += qca8k-leds.o` is conditional on `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT`.

## Control Flow
There is no runtime flow. Kbuild expands object lists from the selected config symbols. When QCA8K is enabled, the common DSA operations and chip/probe implementation are linked together, with LED support added only under the LED support config.

## Dependencies
- Consumes symbols declared in the local `Kconfig`.
- Depends on Kbuild composite-object rules for `qca8k-y`.
- The source files depend on kernel DSA, regmap, MDIO, phylink, and optional LED infrastructure.

## Integration Points
- The build graph ensures `qca8k-common.c` symbols are available to `qca8k-8xxx.c`.
- `qca8k-leds.c` is only linked when the header prototype in `qca8k_leds.h` resolves to the real function.
- The resulting objects integrate into the broader `drivers/net/dsa` build.

## Risks
- Removing a required `qca8k-y` component would leave unresolved symbols or missing DSA callbacks.
- Adding LED objects outside the config guard can break builds where LED class support is unavailable.
- Object ordering is simple here, but composite objects still need all exported internal symbols to be compiled into the same module.

## Test/Build Signals
- `make M=drivers/net/dsa/qca` with AR9331 enabled should emit `ar9331.o`.
- QCA8K builds should produce a composite `qca8k.o`.
- LED-enabled QCA8K builds should include `qca8k-leds.o`; LED-disabled builds should not reference it.
