# Research: sources/linux/drivers/phy/samsung/phy-samsung-usb2.h

## Purpose
This header defines the shared data contract between the common Samsung USB2 PHY provider and the SoC-specific Samsung/S5P/Exynos PHY implementations. It does not implement behavior; it describes the driver state, per-PHY state, callback layout, and external configuration symbols used by `phy-samsung-usb2.c`.

## Important APIs/Data Structures
`struct samsung_usb2_phy_instance` represents one exported PHY and stores its SoC callback descriptor, `struct phy *`, parent driver, and internal/external counters. `struct samsung_usb2_phy_driver` stores shared clocks, regulator, reference rate/value, register bases, syscon regmaps, spinlock, and a flexible array of instances. `struct samsung_usb2_common_phy` supplies per-instance `power_on`/`power_off` callbacks, ID, and label. `struct samsung_usb2_phy_config` supplies the instance array, reference-clock conversion callback, instance count, and mode/refclk feature flags.

## Control Flow
The header shapes probe-time allocation and runtime dispatch: the common driver allocates `struct samsung_usb2_phy_driver` large enough for `num_phys`, then each instance points at an entry in `phys`. Runtime PHY operations call the function pointers supplied by those entries.

## Dependencies
It includes clk, generic PHY, device, regmap, spinlock, and regulator consumer headers. It also defines `KHZ` and `MHZ` helpers for SoC-specific clock conversion code.

## Integration Points
The `extern const struct samsung_usb2_phy_config ...` declarations are resolved by SoC-specific compilation units. Build-time config guards in the common driver determine which of these symbols are referenced in the OF match table.

## Risks
The structure layout is shared ABI inside the kernel build: adding fields or changing callback semantics affects all Samsung USB2 PHY variant files. `char *label` is mutable by type even though labels are normally static strings.

## Test/Build Signals
Successful builds require any referenced `extern` configuration symbol to be provided by the selected Samsung PHY variant object. Compile failures here usually indicate mismatched SoC option selection or structure field drift between common and variant code.
