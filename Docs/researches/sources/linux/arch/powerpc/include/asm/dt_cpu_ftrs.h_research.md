# Research: sources/linux/arch/powerpc/include/asm/dt_cpu_ftrs.h

## Purpose
Declares the newer device-tree based CPU feature discovery path using `/cpus/features`.

## Important APIs/data structures
The public interface is `dt_cpu_ftrs_init(void *fdt)`, `dt_cpu_ftrs_scan()`, and `dt_cpu_ftrs_in_use()`, with no-op stubs when `CONFIG_PPC_DT_CPU_FTRS` is disabled.

## Control flow
Boot code can initialize the feature parser from the FDT, later scan/populate runtime state, and query whether DT-driven feature discovery displaced older PVR-based logic.

## Dependencies
Depends on `linux/types.h` and `uapi/asm/cputable.h`; real behavior is config-gated by `CONFIG_PPC_DT_CPU_FTRS`.

## Integration points
Used by CPU identification and feature-advertisement code on systems that publish architectural capabilities in the device tree.

## Risks
Stubs make the API safe to call in all builds, but behavior silently changes by config. Real correctness depends on DT contents matching hardware capability.

## Test/build signals
Build signals include both enabled and stubbed configurations compiling. Runtime confidence comes from correct feature discovery on DT-capable systems.
