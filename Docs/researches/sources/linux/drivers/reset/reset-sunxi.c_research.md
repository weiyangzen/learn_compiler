# Research: sources/linux/drivers/reset/reset-sunxi.c

## Purpose
Provides early reset-controller registration for Allwinner Sun6i A31 AHB1 reset hardware before normal platform drivers can run.

## Important APIs/Data Structures
Uses `struct reset_simple_data` and exported `reset_simple_ops`, with active-low reset semantics and reset count equal to mapped resource size in bits.

## Control Flow
`sun6i_reset_init()` iterates matching early nodes and calls `sunxi_reset_init()`. The init function allocates state, translates the OF address, reserves and maps the region, initializes the spinlock, configures `rcdev`, marks resets active-low, and calls `reset_controller_register()`.

## Dependencies
Depends on early OF matching/address helpers, direct memory region reservation and ioremap, reset-simple operations, spinlocks, and reset-controller core.

## Integration Points
The early compatible is `allwinner,sun6i-a31-ahb1-reset`. Later Allwinner clock-reset style controllers are handled by the simple reset platform driver.

## Risks
The successful path is manually managed and has no devm cleanup. `request_mem_region()` failure prevents registration, and there is no release if `ioremap()` fails after reserving the region.

## Test/Build Signals
Build coverage requires the Sunxi early init hook and reset-simple exports. Runtime validation is early reset registration before dependent devices probe and correct active-low behavior.
