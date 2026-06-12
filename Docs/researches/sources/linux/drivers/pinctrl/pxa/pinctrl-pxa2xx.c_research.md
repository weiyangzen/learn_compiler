# Research: sources/linux/drivers/pinctrl/pxa/pinctrl-pxa2xx.c

## Purpose
This file implements the shared Marvell PXA2xx pinctrl, pinmux, and pinconf logic used by PXA25x and PXA27x wrappers. It converts SoC pin/function description tables into pinctrl groups and functions, programs alternate-function and direction registers, and manages low-power sleep-state configuration.

## Important APIs and Data Structures
Important callbacks are `pxa2xx_pctrl_get_groups_count()`, `pxa2xx_pctrl_get_group_name()`, `pxa2xx_pctrl_get_group_pins()`, `pxa2xx_pmx_set_mux()`, `pxa2xx_pmx_gpio_set_direction()`, `pxa2xx_pconf_group_get()`, `pxa2xx_pconf_group_set()`, and exported `pxa2xx_pinctrl_init()`. Key structures come from `pinctrl-pxa2xx.h`: `struct pxa_pinctrl`, `struct pxa_desc_pin`, and `struct pxa_desc_function`.

## Control Flow
Initialization allocates driver state, sizes register-bank pointer arrays from the maximum pin number, stores register bases from the SoC wrapper, builds pin descriptors, creates one group per pin, discovers unique function names, associates each function with all compatible pin groups, and registers the pinctrl device. Mux selection looks up the function description for a specific pin/group, writes the alternate-function bits in GAFR, and updates GPDR direction. GPIO direction changes only update GPDR. Pinconf group get/set reads or writes the sleep-state bit in PGSR.

## Dependencies
The implementation depends on shared PXA description macros/tables, platform devices, MMIO accessors, spinlocks for register updates, generic pinconf DT parsing, `pinctrl-utils.c` cleanup, and the pinctrl/pinmux/pinconf core.

## Integration Points
PXA25x and PXA27x source files call `pxa2xx_pinctrl_init()` with their static pin tables and register bases. The pinctrl core uses the descriptor callbacks for state selection and DT parsing. GPIO consumers use the pinmux GPIO direction callback when routed through pinctrl.

## Risks
All groups are single-pin groups, so DT authors must compose peripheral states from multiple pin entries. Function lookup matches by pin name and function name; duplicated function names on one pin with different direction/mux values could be ambiguous because the first match wins. Register writes are protected by a spinlock, but there is no explicit validation of bank base pointer completeness beyond allocation.

## Test and Build Signals
Build signals include GPL export resolution for `pxa2xx_pinctrl_init()` and successful compilation with generic pinconf. Runtime validation should inspect generated groups/functions, select alternate functions, switch GPIO directions, and verify sleep-state pinconf readback.
