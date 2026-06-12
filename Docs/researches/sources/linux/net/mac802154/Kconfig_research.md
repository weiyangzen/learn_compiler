# Research: sources/linux/net/mac802154/Kconfig

## Purpose

`Kconfig` defines the build-time option for the generic IEEE 802.15.4 SoftMAC networking stack, `MAC802154`.

## Important APIs and Data Structures

- Defines `config MAC802154` as a tristate option named "Generic IEEE 802.15.4 Soft Networking Stack (mac802154)".
- Depends on `IEEE802154`.
- Selects crypto and checksum support: `CRC_CCITT`, `CRYPTO`, `CRYPTO_AUTHENC`, `CRYPTO_CCM`, `CRYPTO_CTR`, and `CRYPTO_AES`.

## Control Flow

There is no runtime control flow. Build configuration flow enables mac802154 only when the base IEEE 802.15.4 stack is available, and it may be built into the kernel, built as a module, or disabled.

## Dependencies

The option depends on the broader IEEE 802.15.4 subsystem and selects crypto primitives needed by link-layer security support.

## Integration Points

The Makefile consumes `CONFIG_MAC802154` to build `mac802154.o`. Users selecting SoftMAC IEEE 802.15.4 devices enable this option; HardMAC devices can leave it disabled.

## Risks

The help text explicitly notes that this implementation is not certified or feature-complete. Selecting crypto dependencies here couples SoftMAC builds to LLSEC algorithm availability. Disabling the option removes all mac802154 objects even if drivers expect the SoftMAC stack.

## Test and Build Signals

Build signals include `CONFIG_MAC802154=y` linking mac802154 into the kernel, `CONFIG_MAC802154=m` producing a module, and clean dependency resolution when `IEEE802154` is enabled. Configuration tests should verify that selected crypto symbols are available for LLSEC code.
