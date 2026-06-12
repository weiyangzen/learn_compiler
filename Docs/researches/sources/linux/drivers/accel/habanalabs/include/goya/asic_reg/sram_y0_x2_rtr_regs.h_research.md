# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x2_rtr_regs.h

## Purpose
This header provides the MMIO offsets for the SRAM router at coordinate `Y0_X2`. Like the other per-tile router headers, it models arbitration policy and debug state for traffic entering and leaving an SRAM-local interconnect node.

## Important APIs/Data Structures
The namespace `mmSRAM_Y0_X2_RTR_*` contains HBW and LBW clusters with east/west/local read-request arbiters, maximum-credit registers, data arbitration registers, and write-response arbiters. Debug readback appears as `DBG_E_ARB`, `DBG_W_ARB`, `DBG_L_ARB`, and corresponding `*_ARB_MAX` registers.

## Control Flow
The apparent operating model is static provisioning followed by runtime inspection. Initialization code would set router preferences or credits, and performance/debug code would later sample the debug registers while exercising SRAM traffic through the `Y0_X2` node.

## Dependencies
This file depends on the shared IC router hardware design and on neighboring mesh links. Because there are no masks here, callers depend on separate knowledge of how each arbitration register is encoded.

## Integration Points
The coordinate-specific namespace makes this header fit naturally into topology-aware code that enumerates SRAM tiles. It also integrates with any fabric-dump or congestion-analysis tooling that compares per-router arbitration state across a row or plane.

## Risks
Nearly identical per-instance files encourage automation, but they also make it easy to use the wrong base symbol set. Another risk is assuming the same traffic pattern should produce the same debug state across all tiles; local SRAM placement and neighboring load can make `X2` behave differently even with identical programming.

## Test/Build Signals
Compilation confirms the macro set. Runtime validation would come from successful accesses at the `X2` addresses, expected response to injected east/west/local traffic, and debug snapshots that change coherently when this router’s neighboring links are stressed.
