# Research: sources/linux/arch/arm/mach-omap2/cm_common.c

## Purpose
This file is the generic OMAP2+ CM front-end. It stores the active SoC backend dispatch table, initializes CM MMIO bases from device tree, exposes wrapper APIs for module and clockdomain operations, and initializes CM clock providers where needed.

## Important APIs/Data Structures
The critical state is `cm_ll_data`, a pointer to the currently registered backend implementation, plus global `cm_base` and `cm2_base` mappings. Exported APIs include `cm_split_idlest_reg()`, `omap_cm_wait_module_ready()`, `omap_cm_wait_module_idle()`, `omap_cm_module_enable()`, `omap_cm_module_disable()`, `omap_cm_xlate_clkctrl()`, `cm_register()`, `cm_unregister()`, `omap2_cm_base_init()`, and `omap_cm_init()`. `omap_cm_dt_match_table[]` maps DT compatibles to `struct omap_prcm_init_data`.

## Control Flow
Wrapper functions first validate that the backend registered the required callback, then dispatch the operation. `cm_register()` and `cm_unregister()` enforce single-backend ownership. `omap2_cm_base_init()` scans DT nodes matching known PRCM compatibles, maps their MMIO resources, populates `cm_base` or `cm2_base`, stores node pointers in init data, and invokes backend init when the required instances are ready. `omap_cm_init()` performs a second pass to initialize clock providers for CM blocks that expose clocks.

## Dependencies
It depends on `cm2xxx.h`, `cm3xxx.h`, `cm33xx.h`, `cm44xx.h`, and `clock.h`, plus OF helpers from `<linux/of.h>` and `<linux/of_address.h>`. Backend init functions from those implementation files are central dependencies.

## Integration Points
Every SoC-specific CM backend registers through this file. The broader OMAP clock and power-management code calls the generic wrapper APIs declared in `cm.h` and implemented here. DT bindings determine which backend and which CM blocks are initialized.

## Risks
The backend registration model allows only one active `cm_ll_data`, so ordering mistakes or double registration produce failures. Initialization depends heavily on DT compatibility strings and on the correct `offset` values in `omap_prcm_init_data`; bad metadata can map the wrong virtual base silently. The file also has to coordinate split-block SoCs like OMAP4 or DRA7 where backend init must wait until both CM base mappings are available.

## Test/Build Signals
Build signals include successful compilation with the relevant SoC config combinations and successful linkage to backend init symbols. Runtime signals are successful DT matching, non-null CM base mappings, successful backend registration, and working module or clock operations through the generic wrappers.
