# Research: sources/linux/drivers/clk/zynqmp/clkc.c

## Purpose
Top-level ZynqMP clock-controller driver that queries firmware for clock names, parents, topology, and attributes, then instantiates the resulting Common Clock Framework providers.

## Important APIs/Data Structures
- functions: zynqmp_is_valid_clock, zynqmp_get_clock_name, zynqmp_get_clock_type, zynqmp_pm_clock_get_num_clocks, zynqmp_pm_clock_get_name, zynqmp_pm_clock_get_topology, zynqmp_clk_map_common_ccf_flags, zynqmp_pm_clock_get_parents, zynqmp_pm_clock_get_attributes, __zynqmp_clock_get_topology
- data structures: clock_parent, zynqmp_clock, clock_topology, name_resp, topology_resp, parents_resp, attr_resp, clk_hw
- enums: clk_type
- static tables/arrays: zynqmp_clock_of_match
- macros/constants: MAX_PARENT, MAX_NODES, MAX_NAME_LEN, PARENT_CLK_SELF, PARENT_CLK_NODE1, PARENT_CLK_NODE2, PARENT_CLK_NODE3, PARENT_CLK_NODE4, PARENT_CLK_EXTERNAL, END_OF_CLK_NAME

## Control Flow
Entry into the file is usually via registration hooks such as zynqmp_clock_driver. The implementation then revolves around zynqmp_is_valid_clock, zynqmp_get_clock_name, zynqmp_get_clock_type, zynqmp_pm_clock_get_num_clocks, zynqmp_pm_clock_get_name, zynqmp_pm_clock_get_topology. Probe-style drivers first acquire MMIO, clocks, IRQs, or firmware metadata, then populate framework structures and register them with the core subsystem. For ZynqMP clock discovery, control flow repeatedly queries platform-management firmware for names, topology, parents, and attributes before instantiating per-node clock hardware objects.

## Dependencies
- include dependencies: <linux/bitfield.h>, <linux/clk.h>, <linux/clk-provider.h>, <linux/module.h>, <linux/of.h>, <linux/platform_device.h>, <linux/slab.h>, <linux/string.h>, "clk-zynqmp.h"
- depends on the Common Clock Framework for `clk_hw`, `clk_ops`, and clock registration or parent/rate negotiation helpers
- depends on ZynqMP platform-management firmware query APIs to discover or program clock topology
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems

## Integration Points
- init and registration hooks: zynqmp_clock_driver
- publishes clock providers to DT consumers so downstream device drivers can resolve named clocks
- integrates with the platform bus, so device instantiation is delegated to DT or ACPI match tables

## Risks
- Clock code is register- and topology-sensitive; wrong parent IDs, divider math, or enable sequencing can stall downstream IP blocks or destabilize the whole SoC clock tree.

## Test/Build Signals
- Probe success is a key runtime signal: the platform device should bind, map its resources, and register its clock or timer hooks without deferral loops or resource errors.
- Clock-driver validation comes from successful consumer clock lookups, sensible parent/rate reporting in debugfs, and no warnings during rate changes or late unused-clock handling.
