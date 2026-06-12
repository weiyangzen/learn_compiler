# Research: sources/linux/arch/arm/mach-omap1/mux.c

## Purpose
OMAP1 pin-multiplexing implementation. It defines the pin configuration database and the logic that writes mux, pull-down, and pull-up/down registers for named pin functions requested by board code.

## Important APIs/Data Structures
- `omap1xxx_pins[]`: large static `pin_config` table naming muxable OMAP1 pins and their register settings.
- `struct omap_mux_cfg arch_mux_cfg` and `mux_cfg`: registered mux configuration backend.
- `omap_cfg_reg()`: exported API that board code uses to request a named mux setting.

## Control Flow
- `omap1_mux_init()` registers the OMAP1 pin table through `omap_mux_register()`.
- `omap_cfg_reg(index)` looks up the requested table entry and delegates to the registered `cfg_reg` callback.
- The low-level writer uses a spinlock, patches mux bits, and optionally configures pull and PU/PD state according to the selected `pin_config`.

## Dependencies
- Depends on `mux.h` and `hardware.h`.
- Board files throughout this subset call `omap_cfg_reg()` for UART, MMC, camera, CF, I2C, and USB pin setup.

## Integration Points
- Serves as the shared pin-control layer for all non-DT OMAP1 board files.
- The configuration table spans multiple SoC families, and comments document known errata and conflicts between alternate functions.

## Risks
- The table is dense, manual, and multi-family, so mistakes can cause silent peripheral conflicts.
- Many boards rely on explicit mux calls during `init_machine`; if a needed entry is missing or wrong, the failure appears later in unrelated drivers.

## Test/Build Signals
- Build signals are successful compilation under `CONFIG_OMAP_MUX` and export of `omap_cfg_reg`.
- Runtime signals include working serial, I2C, USB, MMC, camera, and CF interfaces after board init requests their mux settings.
