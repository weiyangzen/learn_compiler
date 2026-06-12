# Research: sources/linux/drivers/net/dsa/qca/Kconfig

## Purpose
This Kconfig file declares build-time configuration for Qualcomm Atheros DSA switch drivers in the `qca` directory: AR9331, QCA8K, and optional QCA8K LED support.

## Important APIs/Data Structures
- `NET_DSA_AR9331`: tristate for the AR9331 built-in switch driver.
- `NET_DSA_QCA8K`: tristate for QCA8K-family switch chips.
- `NET_DSA_QCA8K_LEDS_SUPPORT`: bool for QCA8K switch LED class integration.
- Selected symbols include `NET_DSA_TAG_AR9331`, `NET_DSA_TAG_QCA`, and `REGMAP`.

## Control Flow
There is no runtime control flow. Kconfig dependency resolution decides whether objects in the matching Makefile are compiled. AR9331 and QCA8K can be independently enabled. LED support is only visible when QCA8K is enabled and the LED class/triggers requirements are satisfied.

## Dependencies
- `NET_DSA` is required for AR9331.
- QCA8K selects DSA tagger and regmap support.
- QCA8K LEDs depend on QCA8K, LED class availability, and `LEDS_TRIGGERS`.

## Integration Points
- The local Makefile consumes these symbols to include `ar9331.o`, the composite `qca8k.o`, and optionally `qca8k-leds.o`.
- DSA tag protocol selection must match the driver return values in `ar9331.c` and `qca8k-8xxx.c`.
- LED support controls whether `qca8k_setup_led_ctrl()` is real or an inline no-op in `qca8k_leds.h`.

## Risks
- LED support has a mixed built-in/module dependency constraint; invalid combinations would otherwise create unresolved LED references.
- Enabling a switch driver without the required tag protocol would break traffic tagging, so the `select NET_DSA_TAG_*` lines are important.
- Kconfig text changes can unexpectedly alter which driver objects are built across many kernel configurations.

## Test/Build Signals
- Build signal: `CONFIG_NET_DSA_AR9331=m/y` should build `ar9331.o`.
- Build signal: `CONFIG_NET_DSA_QCA8K=m/y` should build `qca8k-common.o` and `qca8k-8xxx.o` into `qca8k.o`.
- Build signal: `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT=y` should add `qca8k-leds.o` and require LED trigger support.
