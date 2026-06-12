# Research: sources/linux/drivers/memory/mvebu-devbus.c

## Purpose
This driver configures Marvell EBU/Orion device-bus timing registers for external NOR, NAND, SRAM, or FPGA devices, then populates the child bus devices after timings are programmed.

## Important APIs/Data Structures
`struct devbus_read_params` and `struct devbus_write_params` hold bus width and timing values after conversion to clock ticks. `struct devbus` stores the device, mapped register base, and tick period in picoseconds. Register packing differs between Armada-style two-register layout and Orion-style single-register layout with split extension bits.

## Control Flow
Probe maps the controller resource, enables the clock, derives the tick period, optionally keeps bootloader configuration when `devbus,keep-config` is present, otherwise reads required timing properties from the device-tree node, converts picoseconds to ticks, and writes Orion or Armada timing registers. It then calls `of_platform_populate()` so children probe only after the bus is configured.

## Dependencies
The driver uses OF platform/address helpers, platform MMIO mapping, clocks, and standard MMIO writes. It relies on device-tree timing properties such as `devbus,bus-width`, `devbus,badr-skew-ps`, `devbus,acc-first-ps`, and write timing properties.

## Integration Points
It binds to `marvell,mvebu-devbus` and `marvell,orion-devbus`. The compatible decides which timing properties are required and how values are packed. Child devices live below the devbus node and are explicitly populated by this driver.

## Risks
All required properties must be present unless `devbus,keep-config` is set. There is no explicit max-field validation after tick conversion, so oversized timing values may overflow fields when packed. Clock-rate division assumes a nonzero `clk_get_rate(clk) / 1000`.

## Test/Build Signals
Build signals are normal module compilation and OF match table generation. Runtime signals include successful clock enable, debug logs showing picosecond-to-tick conversions, correct child-device probe ordering, and working external-memory access on both Orion and Armada layouts.
