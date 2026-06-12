# Research: sources/linux/drivers/net/ethernet/wiznet/Makefile

## Purpose
This Makefile maps WIZnet Kconfig symbols to their driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_WIZNET_W5100) += w5100.o`.
- `obj-$(CONFIG_WIZNET_W5100_SPI) += w5100-spi.o`.
- `obj-$(CONFIG_WIZNET_W5300) += w5300.o`.

## Control Flow
Kbuild includes each object when the corresponding Kconfig symbol is enabled as built-in or module.

## Dependencies
- Symbols from `wiznet/Kconfig`.
- Source files `w5100.c`, `w5100-spi.c`, and `w5300.c`.

## Integration Points
- Builds the common W5100 platform/MMIO driver, the optional W5100-family SPI transport, and the W5300 platform driver.
- `w5100-spi.o` depends on exported symbols from `w5100.o`.

## Risks
- Selecting SPI without the base W5100 driver would fail, but Kconfig dependencies are intended to prevent that.
- New WIZnet transports or chips need explicit object additions here.

## Test/Build Signals
- Build output should include only the objects matching selected WIZnet symbols.
- Link success confirms `w5100-spi.o` can resolve shared `w5100` exports.
