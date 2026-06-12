# Research: sources/linux/arch/microblaze/kernel/cpu/cpuinfo-static.c

## Purpose
Builds `struct cpuinfo` from device-tree properties plus kernel configuration defaults when full PVR decoding is unavailable or used only as a later override.

## Important APIs/Data Structures
The main API is `set_cpuinfo_static(struct cpuinfo *ci, struct device_node *cpu)`. It relies on `fcpu()` property reads, compile-time config macros such as `CONFIG_XILINX_MICROBLAZE0_USE_BARREL`, and the lookup tables declared in `cpuinfo.c`.

## Control Flow
The function reads instruction, multiplier, FPU, exception, cache, bus, MMU, debug, and user PVR properties from the CPU node. It compares selected DTS capabilities against kernel configuration and logs mismatches. It synthesizes line-length defaults when the DTS omits them, resolves CPU version and FPGA family strings into numeric codes using the shared lookup tables, and applies a small historical fixup for one hardware/version combination.

## Dependencies
Depends on device-tree property naming conventions, `asm/cpuinfo.h`, `asm/pvr.h`, and the config namespace produced by the platform build.

## Integration Points
`setup_cpuinfo()` always uses this path when no usable full PVR data is available. The populated `cpuinfo` object drives cache setup, timer reporting, and `/proc/cpuinfo`.

## Risks
This path is only as accurate as DTS and kernel config consistency. The code emits warnings but still proceeds, so a stale board description can silently shape later low-level behavior.

## Test/Build Signals
Runtime signals are the mismatch `pr_err()` calls for instruction, multiplier, and FPU options. Build signal is dependence on `CONFIG_XILINX_MICROBLAZE0_*` constants.
