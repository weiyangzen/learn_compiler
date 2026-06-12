# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x0_rtr_regs.h

## Purpose
This header maps the SRAM router instance at fabric coordinate `Y0_X0`. It appears to be an interconnect router local to an SRAM slice, with separate high-bandwidth and low-bandwidth arbitration controls and debug visibility.

## Important APIs/Data Structures
The `mmSRAM_Y0_X0_RTR_*` namespace is organized into HBW and LBW register families. Each family exposes read-request arbiters for east, west, and local links, maximum-credit or maximum-arbitration registers for the same directions, data arbitration registers, and write-response arbitration registers. A final debug cluster provides `DBG_*_ARB` and `DBG_*_ARB_MAX` visibility for east, west, and local paths.

## Control Flow
There is no code flow, but the register names imply a tuning and observation cycle. Software would program arbitration or credit-related values for HBW/LBW traffic during initialization, then inspect debug arbiter state after running traffic to understand fairness or congestion on the SRAM-adjacent router.

## Dependencies
This router instance depends on the broader fabric topology and on neighboring links represented by east, west, and local directions. Bitfield semantics are absent here, so practical use depends on related mask definitions elsewhere for similar router prototypes or on existing driver knowledge.

## Integration Points
The block integrates with SRAM access performance tuning and interconnect diagnostics. Its coordinates identify it as one physical instance among several nearly identical routers, so higher-level code likely iterates over these headers to configure or dump multiple fabric nodes uniformly.

## Risks
Coordinate-specific headers are easy to misuse if a caller selects the wrong instance for a given physical SRAM tile. The duplication across HBW and LBW also increases the chance of configuring only one traffic class and misreading the resulting behavior. Debug registers may reflect transient arbitration state and therefore require careful sampling.

## Test/Build Signals
Compilation proves only that the per-instance macros exist. Runtime validation would come from consistent readback across the X0 router, observable arbitration changes when traffic direction changes, and expected debug-state differences between HBW and LBW workloads targeted at the SRAM tile.
