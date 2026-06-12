# Research: sources/linux/arch/arm/mach-shmobile/setup-sh73a0.c

## Purpose
This file registers the SH73A0 DT machine descriptor and performs the SoC-specific L2 cache controller initialization. It binds SH73A0 to its SMP backend and the shared late-init path.

## Important APIs/Data Structures
The main logic is `sh73a0_generic_init()`, which conditionally calls `l2x0_init()` with SH73A0-specific aux values after mapping the controller. The descriptor `DT_MACHINE_START(SH73A0_DT, ...)` assigns `sh73a0_smp_ops`, `sh73a0_generic_init()`, and `shmobile_init_late`.

## Control Flow
When selected by DT compatibility, the descriptor causes machine init to configure the L2 cache if `CONFIG_CACHE_L2X0` is enabled. SMP and late suspend support are then supplied by the referenced shared helpers and operations object.

## Dependencies
It depends on `asm/hardware/cache-l2x0.h`, `common.h`, `sh73a0.h`, and the fixed L2 controller address. The file assumes the SH73A0 cache controller should always use the documented aux settings.

## Integration Points
This setup file is the entry point that turns on SH73A0-specific SMP and cache policy. It complements `smp-sh73a0.c` and shared Renesas suspend infrastructure.

## Risks
L2 controller initialization is sensitive; wrong aux values can destabilize the memory system. The conditional compile around `CONFIG_CACHE_L2X0` also means behavior changes significantly with configuration.

## Test/Build Signals
Build success requires L2X0 symbols when enabled and linkage with the SH73A0 SMP backend. Runtime confidence comes from stable cache-enabled operation and working secondary CPU bring-up.
