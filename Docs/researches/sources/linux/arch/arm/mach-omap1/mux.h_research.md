# Research: sources/linux/arch/arm/mach-omap1/mux.h

## Purpose
Private OMAP1 mux header. It defines the `pin_config` and `omap_mux_cfg` structures plus a set of macros that compactly describe mux, pull-down, and pull-up/down settings in the static pin tables.

## Important APIs/Data Structures
- Table-building macros `MUX_CFG()` and `MUX_CFG_7XX()`, with debug-sensitive variants of `MUX_REG`, `PULL_REG`, and `PU_PD_REG`.
- `struct pin_config`: normalized representation of a muxable pin entry.
- `struct omap_mux_cfg`: pin table plus configuration callback.
- Declarations for `omap1_mux_init()` and `omap_mux_register()`.

## Control Flow
- No runtime logic except the stubbed `omap1_mux_init()` when mux support is disabled.

## Dependencies
- Includes the generic OMAP1 mux register definitions from `<linux/soc/ti/omap1-mux.h>`.
- Shared by `mux.c` and all code that references named mux indexes.

## Integration Points
- Encodes the schema used by the large pin database in `mux.c`.
- Lets board code remain symbolic (`omap_cfg_reg(UART1_TX)`) instead of hard-coding register writes.

## Risks
- Macro-based encoding is concise but opaque; small mistakes in parameters can scramble register, bit, or pull behavior.
- Conditional debug fields mean structure layout and visibility change slightly with config.

## Test/Build Signals
- Build signal is successful expansion of the mux-table macros and clean compilation with and without mux support.
- Runtime validation is indirect through correct register programming by `mux.c`.
