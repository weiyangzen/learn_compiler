# Research: sources/linux/drivers/vdpa/vdpa_sim/Makefile

## Purpose
This Makefile selects the generic vDPA simulator core and its net/block simulator front ends.

## Important APIs/Data Structures
It maps `CONFIG_VDPA_SIM` to `vdpa_sim.o`, `CONFIG_VDPA_SIM_NET` to `vdpa_sim_net.o`, and `CONFIG_VDPA_SIM_BLOCK` to `vdpa_sim_blk.o`.

## Control Flow
There is no runtime control flow. Kbuild includes each simulator object independently according to its Kconfig symbol.

## Dependencies
The Makefile depends on Kbuild object-selection rules. The net and block front ends depend on the generic simulator core exported APIs from `vdpa_sim.c`/`vdpa_sim.h`.

## Integration Points
The selected objects register simulator management devices that integrate with the vDPA core and generic netlink provisioning path. The net and block simulator modules use the shared core for vDPA operations, worker scheduling, and IOTLB support.

## Risks
Building a front-end object without the core symbols available would fail at link/load time. Kconfig should normally enforce that dependency.

## Test/Build Signals
Build success produces the selected simulator module objects. Runtime signals are management devices named `vdpasim_net` and/or `vdpasim_blk` after their modules initialize.
