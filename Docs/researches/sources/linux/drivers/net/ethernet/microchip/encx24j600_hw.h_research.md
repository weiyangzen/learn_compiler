# Research: sources/linux/drivers/net/ethernet/microchip/encx24j600_hw.h

## Purpose

This header defines the ENCX24J600 hardware contract used by the SPI Ethernet driver and its regmap backend: command opcodes, register addresses, bit definitions, PHY register constants, SRAM sizing, receive-status-vector layout, and backend function prototypes.

## Important APIs/Data Structures

- `struct encx24j600_context` stores the SPI device, main regmap, PHY regmap, regmap mutex, and current bank.
- `devm_regmap_init_encx24j600()` is the device-managed initializer expected by the driver.
- `regmap_encx24j600_spi_write()` and `regmap_encx24j600_spi_read()` are raw SPI backend entry points for data commands.
- Command macros include bank select, reset, packet decrement, DMA operations, TX start, RX enable/disable, and interrupt enable/disable instructions.
- Register macros cover all-bank, banked, and unbanked control registers.
- Bit masks cover `ESTAT`, `EIR`, `ECON1`, `ETXSTAT`, `ERXFCON`, `MACON1`, `MACON2`, `MISTAT`, `ECON2`, `EIE`, `EIDLED`, and PHY control/status registers.
- `struct rsv` models the RX status vector with next-packet pointer, length, and status bits.

## Control Flow

This file contains no executable control flow. It shapes control flow in the C driver by defining which commands reset hardware, enable RX, decrement packet counters, start TX, and select register banks. It also defines how RX status bits are decoded through `RSV_GETBIT()`.

## Dependencies

The header assumes Linux kernel definitions for `struct spi_device`, `struct regmap`, `struct mutex`, `struct device`, `u8`, and related fixed-size types are available from including C files. It is tightly coupled to Linux regmap and SPI usage.

## Integration Points

- Included by `encx24j600.c` and the ENCX24J600 regmap implementation.
- Register and bit definitions are used for netdev open/close, ISR handling, link state, MAC setup, PHY negotiation, ethtool register reads, and SRAM RX/TX movement.
- `SFR_REG_COUNT`, `MAX_FRAMELEN`, `SRAM_SIZE`, `RSV_SIZE`, and SRAM constants define driver-visible hardware limits.

## Risks

- Address and bit definitions are a single source of truth; any mismatch with silicon documentation causes silent misprogramming.
- `RSV_BITMASK(x)` shifts by `(x - 16)`, so callers must only pass documented RSV bit numbers in the expected range.
- Several comments and constants refer to ENC424J600/ENCX24J600 family behavior; maintaining compatibility requires care when adding variants.
- Header prototypes expose raw SPI reads/writes that bypass normal register helpers, so locking discipline must stay consistent in users.

## Test/Build Signals

Compile signals include successful inclusion by the driver and regmap backend with all referenced register and bit names resolving. Runtime signals are indirect: successful soft reset using `EUDAST_TEST_VAL`, valid `EIDLED` device id extraction, correct packet status decoding, PHY autonegotiation, and working ethtool register dumps.
