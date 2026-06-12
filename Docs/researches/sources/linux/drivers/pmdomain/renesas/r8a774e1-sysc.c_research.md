# Research: sources/linux/drivers/pmdomain/renesas/r8a774e1-sysc.c

## Purpose
This file describes the power-area topology for one Renesas SoC variant and exports `r8a774e1_sysc_info` for the shared R-Car/RZ SYSC provider. It is data-driven: the shared driver consumes the table to register generic PM domains.

## Important APIs/Data Structures
The central structure is an array of `struct rcar_sysc_area` entries. Parsed domains are: always-on, ca57-scu, ca57-cpu0, ca57-cpu1, ca57-cpu2, ca57-cpu3, ca53-scu, ca53-cpu0, ca53-cpu1, ca53-cpu2, ca53-cpu3, a3vp, a3vc, a2vc1, 3dg-a, 3dg-b, 3dg-c, 3dg-d, 3dg-e. The table uses dt-binding IDs from `r8a774e1-sysc.h` and flags `PD_ALWAYS_ON, PD_CPU_NOCR, PD_SCU` to identify always-on, CPU, SCU/cache, no-control-register, or delay-sensitive areas.

## Control Flow
There is no runtime algorithm in this file. At early boot, `rcar-sysc.c` selects this `*_sysc_info` through its OF match table, optionally calls the init hook, iterates the area array, creates genpd instances, and links parent/child domains based on the parent ID field. It has no custom init hook; registration is pure table data.

## Dependencies
The file depends on Linux kernel helpers for `ARRAY_SIZE`/bit macros, the SoC dt-binding header for numeric power-domain IDs, and the shared Renesas SYSC header for structure and flag definitions. It programs an external request mask offset/value through the shared driver.

## Integration Points
Integration is through the external `*_sysc_info` symbol declared in the shared header and referenced from the shared driver's compatible table. Device-tree `power-domains` specifiers must use the same binding IDs as the `isr_bit` or `pdr` field in this table.

## Risks
The highest risk is an incorrect parent or ID mapping, which can make genpd attach devices to the wrong hardware island or sequence child domains before their parent. CPU and SCU flags are safety-critical because the shared driver marks them always-on rather than power-cycling them directly.

## Test/Build Signals
Build coverage comes from enabling the matching `CONFIG_SYSC_*` symbol and compiling the shared driver. Runtime signals include successful early init, an OF genpd provider for the SYSC node, no `Failed to add PM subdomain` warnings, and devices successfully resolving their `power-domains` references.
