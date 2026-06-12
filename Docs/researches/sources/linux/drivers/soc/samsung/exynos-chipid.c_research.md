# Research: sources/linux/drivers/soc/samsung/exynos-chipid.c

## Purpose
Registers Samsung Exynos/GS SoC identity from ChipID or OTP registers and starts ASV voltage adjustment using the same regmap.

## Important APIs/Data Structures
- `struct exynos_chipid_variant` describes revision register offsets/shifts and whether the block is efuse/OTP-backed.
- `struct exynos_chipid_info` holds product ID and revision.
- `soc_ids[]` maps product IDs to soc-id strings.
- `exynos_chipid_get_chipid_info()` reads product/revision fields according to variant data.
- `exynos_chipid_probe()` performs regmap setup, soc-device registration, and ASV initialization.

## Control Flow
Probe gets match data, obtains a regmap either from syscon or by mapping an efuse resource with clocked MMIO regmap, reads product/revision, allocates soc attributes, reads root `model` into `machine`, maps product ID to a known SoC name, registers a soc device with devm unregister action, then calls `exynos_asv_init()`.

## Dependencies
Depends on OF platform matching, syscon/regmap, optional clocked MMIO regmap for GS101 OTP, soc bus, root DT model property, and ASV core.

## Integration Points
OF compatibles: `google,gs101-otp`, `samsung,exynos4210-chipid`, and `samsung,exynos850-chipid`. Userspace consumes the soc bus identity; ASV consumes the regmap for voltage binning.

## Risks
Unknown product IDs fail probe with `-ENODEV`, so table coverage must match hardware. Variant revision extraction differs across Exynos generations; wrong shifts/register offsets misreport revision. ASV failure propagates and can fail chipid probe after soc-device registration action is installed.

## Test/Build Signals
Build with `CONFIG_EXYNOS_CHIPID`. Runtime validation is a registered Samsung Exynos soc device with correct model/soc_id/revision and no Product ID or revision read errors.
