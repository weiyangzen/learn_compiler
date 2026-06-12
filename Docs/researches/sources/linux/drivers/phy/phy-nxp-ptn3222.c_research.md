# Research: sources/linux/drivers/phy/phy-nxp-ptn3222.c

## Purpose
This file implements an I2C generic PHY wrapper for the NXP PTN3222 eUSB2 redriver. The driver controls power supplies and an optional reset GPIO but does not program device registers.

## Important APIs/Data Structures
`struct ptn3222` stores the I2C client, PHY, optional reset GPIO, and bulk regulator array. Two supplies are declared with load hints: `vdd3v3` at 11000 uA and `vdd1v8` at 55000 uA. PHY ops are `ptn3222_init()` and `ptn3222_exit()`.

## Control Flow
Probe allocates state, requests an optional reset GPIO initialized high, obtains constant bulk regulators, creates a generic PHY bound to the OF node, stores driver data, and registers a simple OF PHY provider. Init enables both regulators and deasserts reset by driving the GPIO low. Exit asserts reset high and disables the regulators.

## Dependencies
The driver depends on I2C driver infrastructure, GPIO consumers, regulator bulk helpers, OF matching, and generic PHY provider APIs.

## Integration Points
It matches I2C ID `ptn3222` and OF compatible `nxp,ptn3222`. It can be consumed as a generic PHY by an eUSB2 controller or companion PHY that needs redriver lifecycle control.

## Risks
There is no register-level health check, so successful init means only supplies and reset were controlled. The probe error log for `devm_phy_create()` prints `ret`, which may not hold the PHY error. GPIO polarity must be correctly described because the driver assumes high reset/assert and low reset/deassert.

## Test/Build Signals
Build signal is I2C, GPIO, regulator, and generic PHY support. Runtime signal is successful regulator acquisition, optional reset GPIO handling, provider registration, and visible reset/supply transitions around PHY init/exit.
