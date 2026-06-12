# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x1_rtr_regs.h

## Purpose
This header defines the SRAM router instance at coordinate `Y0_X1`. It is structurally identical to the other SRAM router headers and exposes arbitration and debug registers for the local SRAM-connected interconnect node.

## Important APIs/Data Structures
The `mmSRAM_Y0_X1_RTR_*` register set is divided into HBW and LBW sections. Each section contains read-request arbiters for east, west, and local links, maximum-credit style controls, data arbiters, and write-response arbiters. Separate debug arbiter and max-credit debug registers provide readback for east, west, and local routing choices.

## Control Flow
The implied flow is configure then observe. Software can load arbitration-related values for both bandwidth classes before traffic starts, and later sample the debug registers to inspect how the `Y0_X1` router actually distributed access between external and local requesters.

## Dependencies
This block depends on the same IC router prototype as the neighboring SRAM instances and on the physical interconnect links adjacent to `Y0_X1`. Any field-level use requires external knowledge because this header only supplies addresses.

## Integration Points
It integrates with any per-tile fabric setup or debug infrastructure that addresses routers by coordinate. In practice it is likely used alongside the other `sram_y0_x*_rtr_regs.h` files so software can sweep an entire row of SRAM routers.

## Risks
The most obvious risk is confusing this instance with another coordinate because the register names differ only by `X1`. Since the control surface is repetitive, copy-paste errors in bring-up or debug code could silently program the wrong tile. Debug observations also need traffic context or they can be misinterpreted as static configuration.

## Test/Build Signals
Build-time signal is successful symbol resolution. Runtime checks would include matching expected address-space access for the `X1` instance, distinct debug activity relative to neighboring routers under targeted traffic, and sensible HBW/LBW behavior when the SRAM tile is stressed.
