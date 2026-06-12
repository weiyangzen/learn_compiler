# Research: sources/linux/drivers/regulator/mc13892-regulator.c

## Purpose
This file implements the chip-specific regulator provider for the Freescale MC13892 PMIC. It describes MC13892 switchers, LDOs, GPOs, USB-related rails, power-gate outputs, and chip-specific switcher/VCAM behavior on top of the shared MC13xxx regulator core.

## Important APIs/Data Structures
The file defines MC13892 register, mode, and mask constants; voltage tables for switchers and LDOs; and `mc13892_regulators[]`, an indexed array of `struct mc13xxx_regulator`. `mc13892_sw_regulator_ops` handles buck switchers with the special HI voltage-range bit. `mc13892_gpo_regulator_ops` handles GPO and power-gate enable logic using `mc13892_powermisc_rmw()`. A mutable `mc13892_vcam_ops` copy adds VCAM mode callbacks to the base regulator ops during probe.

## Control Flow
`mc13892_regulator_probe()` determines regulator count from DT or platform data, allocates `mc13xxx_regulator_priv`, reads the MC13892 revision, and enables automatic switcher mode on matching 2.0A silicon. It then installs VCAM-specific `set_mode` and `get_mode` callbacks, parses DT regulator children when present, and registers each selected descriptor. Switcher runtime callbacks read or write selector registers while translating between low and HI voltage ranges. GPO callbacks update enable bits in `POWERMISC`, preserving special behavior for GPO4 and power-gate controls.

## Dependencies
The driver depends on `linux/mfd/mc13892.h`, shared MC13xxx MFD register locking/read/write APIs, the shared local header `mc13xxx.h`, regulator core helpers, platform driver support, and module infrastructure.

## Integration Points
It binds as platform driver `mc13892-regulator`, registered at `subsys_initcall()` time. The parent MC13xxx MFD supplies the `struct mc13xxx` and bus locking. DT integration uses the parent PMIC `regulators` node; platform-data integration uses `mc13xxx_regulator_platform_data`.

## Risks
Switcher selector handling is non-trivial because selectors above the low range are represented by a HI bit plus an adjusted selector. SW1 is explicitly exempt from HI-bit manipulation, so changes around this logic can overprogram rails. Probe mutates the global VCAM descriptor ops pointer, which is safe only if done once before registration. Revision-specific automatic mode writes can fail and abort probe after private state allocation but before registration.

## Test/Build Signals
Build tests should link with MC13xxx regulator core and MC13892 MFD definitions. Runtime tests should cover revision read failure, 2.0A auto-mode programming, SW1 versus SW2-SW4 selector transitions across the HI threshold, VCAM mode switching, GPO4-specific behavior, and DT/platform-data regulator enumeration.
