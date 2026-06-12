# Research: sources/linux/drivers/net/dsa/realtek/Makefile

## Purpose
This Makefile describes how Realtek DSA support is built from common code, optional interface transports, and chip-family subdrivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_DSA_REALTEK) += realtek_dsa.o` creates the common Realtek composite object.
- `realtek_dsa-objs := rtl83xx.o` always includes the common RTL83xx core when the parent is enabled.
- Conditional additions include `realtek-mdio.o` and `realtek-smi.o`.
- Separate chip modules are built for `rtl8366.o` and `rtl8365mb.o`.
- `rtl8366-objs` includes core/chip files and optionally `rtl8366rb-leds.o`.

## Control Flow
There is no runtime flow. Kbuild expands these object lists based on Kconfig. The common Realtek module can include one or both transport implementations, while chip subdrivers are separate objects selected by their own symbols.

## Dependencies
- Consumes symbols declared in `realtek/Kconfig`.
- Relies on Kbuild composite-object behavior for `realtek_dsa-objs` and `rtl8366-objs`.
- The transport files depend on the common RTL83xx probe/register/remove helpers.

## Integration Points
- `realtek-mdio.c` and `realtek-smi.c` become part of the common Realtek DSA object when enabled.
- Chip modules use the exported common transport/core symbols and variants declared in `realtek.h`.
- LED object inclusion mirrors the RTL8366RB LED Kconfig symbol.

## Risks
- A chip subdriver without a matching interface transport cannot bind hardware even if it builds.
- Moving transport objects out of `realtek_dsa-objs` would require export and module dependency review.
- LED object inclusion must stay aligned with LED Kconfig constraints.

## Test/Build Signals
- `CONFIG_NET_DSA_REALTEK=y/m` should compile `rtl83xx.o` into `realtek_dsa.o`.
- Enabling MDIO or SMI should add the corresponding transport object to the common composite.
- Enabling RTL8366RB LEDs should add `rtl8366rb-leds.o` to the `rtl8366` composite.
