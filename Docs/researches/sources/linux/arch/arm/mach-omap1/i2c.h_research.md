# Research: sources/linux/arch/arm/mach-omap1/i2c.h

## Purpose
Private header that exposes the shared OMAP1 I2C registration helpers and provides stubbed fallbacks when the OMAP I2C driver is not built.

## Important APIs/Data Structures
- `omap_i2c_add_bus()`: low-level helper declaration.
- `omap_register_i2c_bus()` and `omap_register_i2c_bus_cmdline()`: board-facing APIs, or stub inline no-ops when I2C support is absent.

## Control Flow
- No runtime logic except the conditional stub implementations.

## Dependencies
- Forward-declares `struct i2c_board_info` and `struct omap_i2c_bus_platform_data`.
- Included by `common.h` and board files that need the OMAP1 I2C helper surface.

## Integration Points
- Shields board code from `CONFIG_I2C_OMAP` by making the helper calls compile even when the controller driver is disabled.

## Risks
- Stubbed success return values can hide the absence of I2C support from board code at build time.
- Declaration drift would affect every board using shared OMAP1 I2C registration.

## Test/Build Signals
- Build signal is clean compilation in both enabled and disabled I2C configurations.
- Runtime signal is indirect: when the real helpers are present, board I2C devices should appear; with stubs, they intentionally do not.
