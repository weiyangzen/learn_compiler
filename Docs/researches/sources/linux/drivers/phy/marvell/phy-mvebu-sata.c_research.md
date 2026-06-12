# Research: sources/linux/drivers/phy/marvell/phy-mvebu-sata.c

## Purpose
- Implements a simple Marvell mvebu SATA PHY provider.
- Toggles PLL, IVREF, TX/RX power, and PHY shutdown bits around consumer power state.

## Important APIs/Data Structures
- `struct priv` stores the SATA clock and mapped base address.
- `phy_mvebu_sata_power_on()` enables the clock, sets `SATA_PHY_MODE_2` power bits, clears `CTRL_PHY_SHUTDOWN`, then disables the clock.
- `phy_mvebu_sata_power_off()` clears the same power bits and asserts shutdown.
- `phy_mvebu_sata_ops` provides `.power_on` and `.power_off`.

## Control Flow
- Probe allocates private data, maps the first MMIO resource, gets the `"sata"` clock, creates a single PHY, registers a simple provider, and powers the PHY off to undo possible bootloader state.
- Power-on and power-off both prepare the clock only long enough to access registers.

## Dependencies
- Uses generic PHY, platform MMIO resources, named clock `"sata"`, OF matching, and raw MMIO.
- Registered with `builtin_platform_driver()`, so it is built in rather than module-platform registered.

## Integration Points
- SATA host drivers consume the PHY via OF simple xlate.
- Bootloader state is normalized by the probe-time power-off call.

## Risks
- Clock enable return values are ignored in power paths.
- There is no status polling for PLL readiness.
- The file relies on the consumer or hardware to handle any needed settle delay.

## Test/Build Signals
- Compatible string `marvell,mvebu-sata-phy` identifies the platform device.
- Runtime validation is SATA link training after generic PHY power-on.
