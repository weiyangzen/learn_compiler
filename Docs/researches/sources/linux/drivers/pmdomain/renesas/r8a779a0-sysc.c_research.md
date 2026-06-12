# Research: sources/linux/drivers/pmdomain/renesas/r8a779a0-sysc.c

## Purpose
This file describes the power-area topology for one Renesas SoC variant and exports `r8a779a0_sysc_info` for the shared R-Car Gen4 SYSC provider. It is data-driven: the shared driver consumes the table to register generic PM domains.

## Important APIs/Data Structures
The central structure is an array of `struct rcar_gen4_sysc_area` entries. Parsed domains are: always-on, a3e0, a3e1, a2e0d0, a2e0d1, a2e1d0, a2e1d1, a1e0d0c0, a1e0d0c1, a1e0d1c0, a1e0d1c1, a1e1d0c0, a1e1d0c1, a1e1d1c0, a1e1d1c1, 3dg-a, 3dg-b, a3vip0, a3vip1, a3vip3, a3vip2, a3isp01, a3isp23, a3ir, a2cn0, a2imp01, a2dp0, a2cv0, a2cv1, a2cv4, a2cv6, a2cn2, a2imp23, a2dp1, a2cv2, a2cv3, a2cv5, a2cv7, a2cn1, a1cnn0, a1cnn2, a1dsp0, a1cnn1, a1dsp1. The table uses dt-binding IDs from `r8a779a0-sysc.h` and flags `PD_ALWAYS_ON, PD_CPU_NOCR, PD_SCU` to identify always-on, CPU, SCU/cache, no-control-register, or delay-sensitive areas.

## Control Flow
There is no runtime algorithm in this file. At early boot, `rcar-gen4-sysc.c` selects this `*_sysc_info` through its OF match table, optionally calls the init hook, iterates the area array, creates genpd instances, and links parent/child domains based on the parent ID field. It has no custom init hook; registration is pure table data.

## Dependencies
The file depends on Linux kernel helpers for `ARRAY_SIZE`/bit macros, the SoC dt-binding header for numeric power-domain IDs, and the shared Renesas SYSC header for structure and flag definitions. It does not request external request masking.

## Integration Points
Integration is through the external `*_sysc_info` symbol declared in the shared header and referenced from the shared driver's compatible table. Device-tree `power-domains` specifiers must use the same binding IDs as the `isr_bit` or `pdr` field in this table.

## Risks
The highest risk is an incorrect parent or ID mapping, which can make genpd attach devices to the wrong hardware island or sequence child domains before their parent. CPU and SCU flags are safety-critical because the shared driver marks them always-on rather than power-cycling them directly.

## Test/Build Signals
Build coverage comes from enabling the matching `CONFIG_SYSC_*` symbol and compiling the shared driver. Runtime signals include successful early init, an OF genpd provider for the SYSC node, no `Failed to add PM subdomain` warnings, and devices successfully resolving their `power-domains` references.
