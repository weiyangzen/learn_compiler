# Research: sources/linux/arch/mips/sgi-ip27/ip27-memory.c

## Purpose
Discovers IP27 node memory, builds NUMA topology, and seeds node distance information. The implementation is organized around entry points like `gen_region_mask`, `router_recurse`, `compute_node_distance`, `init_topology_matrix`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `gen_region_mask`, `router_recurse`, `compute_node_distance`, `init_topology_matrix`, `dump_topology`, `slot_getbasepfn`, `slot_psize_compute`, `mlreset`. important local structures include `node_data`. exported symbols include `__node_data`, `__node_distances`. notable register or flag macros include `SLOT_PFNSHIFT`, `PFN_NASIDSHFT`, `rou_rflag`.

## Control Flow
Early boot reaches this file before most drivers are alive; it reads controller state, turns hardware bank descriptions into `memblock` ranges, and then hands off to the generic MM code.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/memblock.h`, `linux/mm.h`, `linux/mmzone.h`, `linux/export.h`, `linux/nodemask.h`, `linux/swap.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `__node_data`, `__node_distances`.

## Risks
Memory discovery bugs are high impact because a wrong bank map or reservation can corrupt RAM long before the root cause is obvious. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/memblock.h`, `linux/mm.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
