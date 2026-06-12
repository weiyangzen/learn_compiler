# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110.h

## Purpose
This header shares small JH7110-specific glue between the common JH71X0 clock helper and the split JH7110 domain drivers.

## Important APIs/Data Structures
`struct jh7110_top_sysclk` carries a bulk-clock array and count for ISP/VOUT domain power management. The header also declares `jh7110_reset_controller_register()` for publishing auxiliary reset devices from each CRG block.

## Control Flow
There is no standalone control flow. Including files use the struct to store top-clock state and call the declared reset helper during probe.

## Dependencies
It depends on `clk-starfive-jh71x0.h` for the shared private clock structure and on generic `clk_bulk_data` definitions via that include chain.

## Integration Points
The header is the narrow contract between `clk-starfive-jh7110-sys.c` and the AON/STG/ISP/VOUT drivers. It allows those domain drivers to reuse the reset auxiliary-device path without duplicating declarations.

## Risks
The interface is intentionally small, but it creates a compile-time dependency on the exact `jh71x0_clk_priv` type. Any refactor of the shared helper or reset helper signature requires synchronized updates across all JH7110 domain drivers.

## Test/Build Signals
Build success is the main signal. Integration failures show up as missing declarations or inconsistent probe-time use of top-clock storage and reset registration.
