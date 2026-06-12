# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x3_rtr_regs.h

## Purpose
This header maps the SRAM router instance located at `Y0_X3`. It exposes the same IC-router control structure seen in adjacent SRAM router headers, focused on arbitration and debug state for the tile-local fabric connection.

## Important APIs/Data Structures
The `mmSRAM_Y0_X3_RTR_*` register families are split into HBW and LBW controls. Within each class, the file defines east/west/local read-request arbiters, bandwidth maxima, data arbiters, and write-response arbiters. Debug support is limited to per-direction arbiter state and max-credit snapshots.

## Control Flow
The file suggests a two-phase usage pattern. First, driver or firmware code configures arbitration-relevant registers for the router. Later, diagnostic code reads the debug registers to understand whether traffic toward east, west, or local resources is being prioritized as intended.

## Dependencies
This instance depends on the same router prototype and surrounding interconnect as the other `sram_y0_x*` files. Practical use also depends on external knowledge of the register field layout and the mapping from logical traffic classes to HBW/LBW paths.

## Integration Points
It integrates with topology-specific setup of SRAM-facing fabric nodes and with row-level performance analysis. Because its interface matches the neighboring instances, generic helper code can likely treat `Y0_X3` as one element in a larger table of router blocks.

## Risks
The repeated structure hides instance-specific mistakes well; code can easily compile while targeting the wrong coordinate. Another risk is over-interpreting the debug registers as persistent counters when they more likely reflect momentary arbiter state or programmed maxima.

## Test/Build Signals
Build validation is simply successful inclusion. Runtime confidence comes from unique, reachable register contents at the `X3` offsets and from debug-state changes that correlate with targeted traffic routed through this specific SRAM node.
