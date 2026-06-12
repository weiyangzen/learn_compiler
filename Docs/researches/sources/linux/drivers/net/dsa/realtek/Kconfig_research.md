# Research: sources/linux/drivers/net/dsa/realtek/Kconfig

## Purpose
This Kconfig file defines build-time configuration for Realtek DSA switch support, including the common Realtek switch family option, MDIO and SMI interface transports, chip subdrivers, tag protocol selection, and optional RTL8366RB LED support.

## Important APIs/Data Structures
- `NET_DSA_REALTEK`: parent tristate for Realtek Ethernet switch family support.
- `NET_DSA_REALTEK_MDIO` and `NET_DSA_REALTEK_SMI`: interface transport selectors.
- `NET_DSA_REALTEK_RTL8365MB` and `NET_DSA_REALTEK_RTL8366RB`: chip-family subdrivers.
- `NET_DSA_REALTEK_RTL8366RB_LEDS`: internal LED support selector for RTL8366RB.
- Selected symbols include `FIXED_PHY`, `IRQ_DOMAIN`, `REALTEK_PHY`, `REGMAP`, `NET_DSA_TAG_RTL8_4`, and `NET_DSA_TAG_RTL4_A`.

## Control Flow
There is no runtime control flow. Kconfig gates which common, interface, and chip objects the Makefile builds. The chip subdrivers require at least one interface transport, while the parent menu warns that both an interface driver and a subdriver are needed for useful runtime behavior.

## Dependencies
- Depends on `NET_DSA` for the parent driver.
- MDIO and SMI transports depend on OF.
- Chip drivers depend on either MDIO or SMI interface support.
- LED support depends on LED class availability and RTL8366RB being enabled.

## Integration Points
- The Realtek Makefile consumes these symbols to compose `realtek_dsa.o` and chip modules.
- Transport headers expose real or stub registration/probe helpers based on the interface symbols.
- Tag protocol selections align with chip-specific DSA operations outside this listed subset.

## Risks
- Enabling the parent without an interface and chip subdriver compiles support that cannot bind useful hardware.
- Incorrect dependency changes can create missing tagger, regmap, IRQ domain, or LED symbols.
- Built-in versus module LED class combinations need careful constraints to avoid link failures.

## Test/Build Signals
- Build signal: parent enabled should build the common `realtek_dsa.o` base.
- Build signal: MDIO/SMI selections should add `realtek-mdio.o` or `realtek-smi.o`.
- Build signal: RTL8365MB and RTL8366RB selections should build their chip modules and select the proper DSA taggers.
