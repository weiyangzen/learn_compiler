# Research: sources/linux/arch/arm/mach-omap2/omap_twl.c

## Purpose
Registers TWL4030/TWL6030 PMIC characteristics with OMAP voltage domains for OMAP3 and OMAP4 platforms, including voltage-selector conversion helpers and PMIC command/register metadata.

## Important APIs/Data Structures
- Conversion helpers: `twl4030_vsel_to_uv()`, `twl4030_uv_to_vsel()`, `twl6030_vsel_to_uv()`, and `twl6030_uv_to_vsel()`.
- PMIC descriptors: `omap3_mpu_pmic`, `omap3_core_pmic`, `omap4_mpu_pmic`, `omap4_iva_pmic`, and `omap4_core_pmic` of type `struct omap_voltdm_pmic`.
- Public init hooks: `omap3_twl_init()` and `omap4_twl_init()`.
- Internal state `is_offset_valid` and `smps_offset` caches the TWL6030 efuse-derived voltage range offset.

## Control Flow
- TWL6030 conversion helpers lazily read `REG_SMPS_OFFSET` once via `twl_i2c_read_u8()` to decide which voltage range formula to use.
- `omap4_twl_init()` rejects non-OMAP4 systems and skips CPCAP-based Motorola boards, then registers PMIC descriptors on `mpu`, `iva`, and `core` voltage domains.
- `omap3_twl_init()` runs only on OMAP34xx and registers descriptors on `mpu_iva` and `core`.

## Dependencies
- Depends on TWL MFD I2C helpers, `voltdm_lookup()`, and `omap_voltage_register_pmic()`.
- Uses SoC detection in `soc.h` and shared PM constants from `pm.h`.

## Integration Points
- Called from the common PM late-init path in `pm.c`.
- Feeds the OMAP voltage layer with the PMIC-specific voltage stepping, addressing, and timeout information needed for DVFS.

## Risks
- The TWL6030 high-voltage mapping includes hardcoded special cases, so unsupported voltages degrade to logged fallback values rather than precise conversion.
- Wrong PMIC registration would corrupt voltage scaling across entire voltage domains.
- CPCAP exclusion is board-detection-based; if compatible strings are wrong, the wrong PMIC backend can register.

## Test/Build Signals
- Build signal is successful compilation with `CONFIG_TWL4030_CORE`.
- Runtime signal is successful voltage-domain registration and stable DVFS/suspend behavior on TWL-backed OMAP3/OMAP4 boards.
