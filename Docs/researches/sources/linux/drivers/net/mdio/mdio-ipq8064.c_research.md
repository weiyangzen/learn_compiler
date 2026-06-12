# Research: sources/linux/drivers/net/mdio/mdio-ipq8064.c

## Purpose
Provides the Qualcomm IPQ8064 MDIO controller driver for clause 22 accesses through an NSS GMAC regmap.

## Important APIs/Data Structures
`struct ipq8064_mdio` stores a regmap for the controller registers. The driver uses a local 32-bit MMIO regmap config with locking disabled and C22 `read`/`write` callbacks.

## Control Flow
Probe maps the OF resource, initializes a no-cache regmap, configures the bus, and registers OF PHY children. Reads write PHY/register/clock-range bits to `MII_ADDR_REG_ADDR`, wait for busy clear, then read data. Writes preload data, issue a write command, delay longer for register 31, and poll busy clear.

## Dependencies
Depends on OF MDIO, regmap MMIO, platform resource mapping, delay helpers, and PHYLIB.

## Integration Points
Matched by `qcom,ipq8064-mdio`; used by IPQ8064 network interface units to expose PHYs.

## Risks
The regmap disables internal locking because MDIO locking is expected to serialize users. Register 31 requires extra delay to avoid garbage follow-up reads. Only C22 callbacks are provided.

## Test/Build Signals
Build under `CONFIG_MDIO_IPQ8064`. Runtime signals include OF PHY registration, stable reads after writes to register 31, and timeout/error returns if the busy bit does not clear.
