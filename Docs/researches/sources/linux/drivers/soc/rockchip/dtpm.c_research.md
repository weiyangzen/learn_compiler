# Research: sources/linux/drivers/soc/rockchip/dtpm.c

## Purpose
Registers a Rockchip RK3399 Dynamic Thermal Power Management hierarchy describing package, CPUs, and GPU power-cap capable nodes.

## Important APIs/Data Structures
- `rk3399_hierarchy[]` is a `struct dtpm_node` array with virtual root `rk3399`, virtual `package`, six CPU DT nodes, and GPU node `/gpu@ff9a0000`.
- `rockchip_dtpm_match_table[]` maps root compatible `rockchip,rk3399` to that hierarchy.
- `rockchip_dtpm_init()` calls `dtpm_create_hierarchy()`.
- `rockchip_dtpm_exit()` calls `dtpm_destroy_hierarchy()`.

## Control Flow
On module init, the driver asks DTPM to create the hierarchy matching the machine compatible. On module exit, it destroys the hierarchy. There is no platform-device probe.

## Dependencies
Depends on DTPM core, OF machine matching, module infrastructure, cpufreq-dt, and panfrost as soft pre-dependencies.

## Integration Points
Integrates with the DTPM framework and thermal/power capping users. Node names must match the RK3399 device tree paths for CPUs and GPU.

## Risks
Hard-coded DT paths are brittle if board DTS uses different node names or addresses. Only RK3399 is covered. The author module string appears to miss a closing angle bracket, which is cosmetic but visible in metadata.

## Test/Build Signals
Build with `CONFIG_ROCKCHIP_DTPM` as a module. Runtime validation is successful hierarchy creation on RK3399 and visible DTPM nodes for package, CPUs, and GPU.
