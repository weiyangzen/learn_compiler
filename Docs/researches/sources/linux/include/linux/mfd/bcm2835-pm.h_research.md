# Research: sources/linux/include/linux/mfd/bcm2835-pm.h

## Purpose
This header defines the minimal shared state for the Raspberry Pi/Broadcom BCM2835 power-management MFD block and supported SoC variants.

## Important APIs/data structures
- `enum bcm2835_soc` distinguishes BCM2835, BCM2711, and BCM2712 PM controller layouts.
- `struct bcm2835_pm` stores the parent device, base PM register mapping, ASB mapping, RP1 video ASB mapping, and selected SoC type.

## Control flow
The file has no functions. Runtime flow is bus/platform probe mapping the register regions, filling `struct bcm2835_pm`, selecting behavior based on `soc`, and sharing the state with reset/power-domain children.

## Dependencies
The file includes `<linux/regmap.h>` but uses `struct device` and `void __iomem` rather than regmap fields directly. It depends on platform resource mapping and SoC-specific PM/reset/power-domain drivers.

## Integration points
BCM2835/BCM2711/BCM2712 power-domain or reset drivers consume the mapped register pointers and SoC enum. The parent MFD/platform driver owns resource acquisition and child device registration.

## Risks
The register pointer set differs by SoC; using `asb` or `rpivid_asb` without checking `soc` and resource availability can dereference invalid mappings. The `regmap.h` include appears unnecessary for this struct and may hide missing includes in consumers.

## Test/build signals
Compile the BCM2835 PM driver family. Runtime checks include successful platform resource mapping, correct SoC selection, child registration, and reset/power-domain operations on each supported SoC without null MMIO access.
