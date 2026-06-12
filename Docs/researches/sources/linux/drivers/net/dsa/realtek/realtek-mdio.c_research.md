# Research: sources/linux/drivers/net/dsa/realtek/realtek-mdio.c

## Purpose
This file implements the MDIO transport layer for Realtek DSA switches. It adapts the common Realtek RTL83xx core to switches controlled through an MDIO device and provides regmap read/write callbacks over the Realtek indirect MDIO command sequence.

## Important APIs/Data Structures
- `realtek_mdio_write()` and `realtek_mdio_read()` implement indirect register access through MDIO control, address, data, and operation registers.
- `realtek_mdio_info` supplies the transport callbacks to the common `rtl83xx_probe()` path.
- `realtek_mdio_probe()`, `realtek_mdio_remove()`, and `realtek_mdio_shutdown()` are exported for MDIO chip drivers.
- `priv->bus`, `priv->mdio_addr`, and `priv->write_reg_noack` are initialized for MDIO-connected devices.

## Control Flow
Probe calls `rtl83xx_probe()` with MDIO transport callbacks, records the MDIO bus and address from the `mdio_device`, assigns the no-ack write path to the normal MDIO write function, and registers the DSA switch through `rtl83xx_register_switch()`. Register reads and writes serialize on `bus->mdio_lock`, select address mode, write the target register address, and issue read or write operations. Remove unregisters the switch and removes common state. Shutdown delegates to common RTL83xx shutdown.

## Dependencies
- Common Realtek definitions from `realtek.h` and common RTL83xx helpers from `rtl83xx.h`.
- Kernel MDIO device and bus APIs, regmap callback conventions, OF, module, and overflow headers.
- Export namespace `REALTEK_DSA` for probe/remove/shutdown symbols.

## Integration Points
- Included in `realtek_dsa.o` when `CONFIG_NET_DSA_REALTEK_MDIO` is enabled.
- MDIO chip drivers call the exported probe/remove/shutdown helpers from their `mdio_driver`.
- The common core consumes `realtek_mdio_info` to create the regmap used by chip operations.

## Risks
- The indirect MDIO command sequence must be ordered exactly; skipping the address operation or using the wrong control register breaks all switch register access.
- MDIO locking is required because the operation uses multiple bus transactions per logical register access.
- This transport treats no-ack writes the same as normal writes, which may not be appropriate for hardware reset cases that stop responding mid-command.
- Any error before unlock must flow through the common unlock path to avoid wedging the bus.

## Test/Build Signals
- Build signal: compiled only with `CONFIG_NET_DSA_REALTEK_MDIO`.
- Probe signal: an MDIO device should call `rtl83xx_register_switch()` successfully after `rtl83xx_probe()`.
- Runtime signal: register reads via regmap should return valid chip IDs and allow chip detection.
- Failure signal: repeated MDIO errors during address or data operations prevent DSA registration.
