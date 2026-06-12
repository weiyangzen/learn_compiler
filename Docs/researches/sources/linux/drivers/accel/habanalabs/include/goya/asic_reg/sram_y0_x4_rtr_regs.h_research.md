# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x4_rtr_regs.h

## Purpose
This header defines the SRAM router instance at coordinate `Y0_X4`. It is another per-node interconnect router map for the SRAM row, exposing control and debug registers for high- and low-bandwidth arbitration around the local tile.

## Important APIs/Data Structures
The `mmSRAM_Y0_X4_RTR_*` macros cover HBW read-request, max-credit, data, and write-response arbiters for east, west, and local links; matching LBW arbiters for the same directions; and a small debug section with per-direction arbiter and maximum-credit state.

## Control Flow
The usage model is inferred from the register groups: configure arbitration or credit-like settings during initialization, then inspect debug registers during traffic analysis or fault diagnosis. Since this is the `X4` endpoint of the observed row fragment, its external link behavior may differ from more central routers even though the register model is the same.

## Dependencies
This block depends on the same IC router design as the other SRAM instances and on the actual physical topology adjacent to `X4`. Software also depends on out-of-band field definitions because the header contains only addresses.

## Integration Points
It integrates with row-wide SRAM fabric configuration, automated register dumps, and performance tooling that compares directional arbitration across router coordinates. The namespace makes it straightforward to substitute this instance into generic code by coordinate.

## Risks
Instance confusion remains the main software risk. There is also a topology risk: code that assumes every router has symmetric east/west behavior may mis-handle an edge router if one neighbor path is absent or behaves differently in hardware despite the shared register model.

## Test/Build Signals
Compilation verifies the symbol set. Runtime validation would include successful access to the `X4` register bank, sensible debug readings under local and cross-router traffic, and expected differences between this router and the more interior SRAM router instances when exercising edge-of-row traffic paths.
