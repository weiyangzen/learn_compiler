# Research: sources/linux/drivers/phy/marvell/phy-pxa-28nm-hsic.c

## Purpose
- Supports the Marvell/PXA1928 28 nm HSIC PHY.
- Programs reference clock divisors, powers the PLL, enables HSIC signaling, and polls lock/calibration/connect status.

## Important APIs/Data Structures
- `struct mv_hsic_phy` stores the PHY handle, platform device, MMIO base, and clock.
- `wait_for_reg()` wraps `readl_poll_timeout()` with millisecond timeout arguments.
- `hsic_ops` provides `.init`, `.power_on`, `.power_off`, and `.exit`.

## Control Flow
- Probe gets the unnamed clock, maps the register resource, creates one PHY, stores private data, and registers a simple provider.
- Init enables the clock, writes PLL reference settings, powers the PLL, and waits up to 100 ms for PLL lock.
- Power-on clears resume SE0 drive, sets HSIC enable, waits for impedance calibration, then waits for the connect interrupt.
- Power-off clears HSIC enable. Exit powers down the PLL and disables the clock.

## Dependencies
- Uses generic PHY, clock framework, platform MMIO, OF matching, delay and polling helpers.
- Compatible string is `marvell,pxa1928-hsic-phy`.

## Integration Points
- HSIC host controller code uses standard `phy_init()`, `phy_power_on()`, `phy_power_off()`, and `phy_exit()` ordering.
- The clock remains enabled after init until exit.

## Risks
- Connect interrupt timeout returns an error from power-on after a warning.
- Init disables the clock on PLL lock failure, so later exit must match successful init usage.
- Fixed PLL divisor constants assume the expected reference clock.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(of, ...)` and module platform driver registration enable autoload.
- Runtime signs are no PLL lock, calibration, or connect timeout messages and working HSIC attachment.
