# Research: sources/linux/arch/powerpc/sysdev/fsl_soc.c

## Purpose
Provides common Freescale SoC helper routines for device-tree derived base addresses and clocks, restart handling through the reset control register, a DIU operations export point, and paravirtual restart/halt hooks for Freescale hypervisors.

## Important APIs/Data Structures
The exported helpers are `get_immrbase()`, `fsl_get_sys_freq()`, `get_brgfreq()`, `get_baudrate()`, and the global `diu_ops`. When `CONFIG_EPAPR_PARAVIRT` is enabled, `fsl_hv_restart()` and `fsl_hv_halt()` are also provided. Internally, the main state is the lazily cached `immrbase`, the static cached frequencies, and the mapped reset control register pointer `rstcr`.

## Control Flow
The clock/base helpers are lazy lookups: they scan the DT on first use, cache results in static variables, and return the cached value afterward. `setup_rstcr()` runs at `arch_initcall` time, searches `global-utilities` nodes for `fsl,has-rstcr`, maps the reset register block, and registers `fsl_rstcr_restart()` as a restart notifier. The hypervisor helpers are simple terminal calls that invoke Freescale hcalls and spin forever after issuing restart/stop.

## Dependencies
Depends on OF tree helpers, restart notifier infrastructure, exported PowerPC machine state (`ppc_md` conventions), CPM/QE configuration macros, MMIO accessors, and Freescale hypervisor call wrappers from `asm/fsl_hcalls.h`.

## Integration Points
This file is a utility provider for other PowerPC board and driver code. Consumers call the exported helpers to discover SoC clocking and IMMR layout, hook into `diu_ops` for display setup, or assign the hypervisor restart/halt routines into machine descriptor callbacks.

## Risks
The helper results are cached forever, so any expectation of dynamic DT overlays or reconfiguration is unsupported. The reset path assumes the `global-utilities` binding and a fixed `0xb0` offset to `rstcr`. On platforms with incomplete DT clock properties, the helpers return `-1`, which pushes error handling into callers.

## Test/Build Signals
The file is gated by several config blocks, so compile coverage depends on the selected Freescale/CPM/DIU/hypervisor options. Runtime success is signaled by exported helpers returning sane values and by restart notifier registration completing during early boot.
