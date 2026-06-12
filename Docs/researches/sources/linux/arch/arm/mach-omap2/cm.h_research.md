# Research: sources/linux/arch/arm/mach-omap2/cm.h

## Purpose
`cm.h` is the common OMAP2+ Clock Management interface header. It defines the abstract callback table used by SoC-specific CM backends and declares the generic front-end helpers used by the wider clock and power-management code.

## Important APIs/Data Structures
The key data structure is `struct cm_ll_data`, which contains function pointers for splitting `IDLEST` addresses, waiting for module state changes, enabling and disabling modules, and translating `CLKCTRL` addresses. Important public APIs are `cm_register()`, `cm_unregister()`, `omap_cm_wait_module_ready()`, `omap_cm_wait_module_idle()`, `omap_cm_module_enable()`, `omap_cm_module_disable()`, `omap_cm_xlate_clkctrl()`, `omap_cm_init()`, and `omap2_cm_base_init()`. The header also exports `cm_base` and `cm2_base` and timeout constants used by multiple backends.

## Control Flow
The header itself has no implementation, but it establishes the dispatch model. SoC-specific code registers a `cm_ll_data` instance, and generic callers route through the wrapper functions declared here. The timeouts are part of that control contract because backend polling helpers use them uniformly.

## Dependencies
It includes `<linux/clk/ti.h>` and `prcm-common.h`, so it sits between Linux clock-provider infrastructure and OMAP PRCM-specific backends. Every backend implementation file such as `cm2xxx.c`, `cm33xx.c`, `cm3xxx.c`, `cm_common.c`, and `cminst44xx.c` depends on it.

## Integration Points
This header is the formal boundary between generic OMAP CM consumers and SoC-specific backends. Clockdomain implementations, hwmod code, and clock provider initialization all rely on the declarations here to stay backend-agnostic.

## Risks
The function-pointer interface is small but critical. Signature drift or inconsistent semantics across backends can produce latent bugs that compile cleanly. The dual-base model with `cm_base` and `cm2_base` also means callers must understand which SoCs expose multiple CM blocks.

## Test/Build Signals
The main build signal is successful compilation of all CM backends and consumers against the shared declarations. Runtime signals are successful `cm_register()` usage, correct wrapper dispatch, and stable module-ready polling across SoC families.
