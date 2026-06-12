# Research: sources/linux/drivers/memory/stm32_omm.c

## Purpose
This file implements the STM32 Octo Memory Manager platform driver for STM32MP25. It configures the OMM control register, validates memory-map partitions for two OSPI children, manages AMCR syscfg settings, resets child OSPI instances before OMM programming, and handles runtime/system PM.

## Important APIs and Data Structures
`struct stm32_omm` stores the OMM memory-map resource, three clocks (`omm`, `ospi1`, `ospi2`), two child reset controls, the OMM register base, saved control-register value, child count, and whether the OMM state should be restored on resume.

Important functions are `stm32_omm_set_amcr()`, `stm32_omm_toggle_child_clock()`, `stm32_omm_disable_child()`, `stm32_omm_configure()`, `stm32_omm_check_access()`, `stm32_omm_probe()`, `stm32_omm_remove()`, and PM callbacks.

## Control Flow
Probe maps the named `regs` resource and obtains the named `memory_map` resource. It scans exactly two child nodes, checks firewall access for each, stores child count, enables runtime PM, checks firewall access for the OMM node, obtains released exclusive child resets, then either configures OMM when OMM and both children are accessible or only validates the existing AMCR state when access is denied. Finally it populates child devices.

Configuration obtains OMM and OSPI clocks, resets both OSPI children to ensure their enable bits are clear, runtime-resumes the OMM clock, computes the maximum child clock rate, resets OMM, reads the current control register, applies optional `st,omm-mux` and `st,omm-req2ack-ns`, optionally enables both OSPI clocks for mux mode, applies optional `st,omm-cssel-ovr`, writes the control register, updates/checks AMCR, and runtime-suspends.

`stm32_omm_set_amcr()` resolves memory regions named `ospi1` and `ospi2`, ensures each is inside the OMM memory-map aperture, ensures the two regions do not overlap, derives AMCR from the OSPI2 region size in 64 MiB units, optionally writes syscfg, and checks the readback value for DT coherency.

Suspend disables child clocks when mux mode is restored and selects sleep pinctrl. Resume disables children, restores OMM control and AMCR state, and re-enables child clocks if mux mode requires them.

## Dependencies
The driver depends on platform named resources, OF address parsing, OF platform population, regmap syscon phandle arguments, firewall access APIs from `linux/bus/stm32_firewall_device.h`, clocks, resets, pinctrl PM, runtime PM, and MMIO access.

## Integration Points
The OF compatible is `st,stm32mp25-omm`. Required DT concepts include two child OSPI nodes, `memory-region`/`memory-region-names` entries for `ospi1` and `ospi2`, named resources `regs` and `memory_map`, `st,syscfg-amcr`, OMM/OSPI clocks, and child reset names `ospi1`/`ospi2`. The driver integrates with child devices through `devm_of_platform_populate()`.

## Risks
`stm32_omm_set_amcr()` initializes the previous resource from the current resource before the current resource is filled on the first iteration, relying on the overlap check only running on the second iteration. Access-denied paths skip active OMM programming and depend on existing firmware state matching DT. Mux mode intentionally keeps both OSPI clocks enabled, so remove/suspend must balance them. AMCR coherence depends on region size being an exact hardware-meaningful multiple of 64 MiB.

## Test and Build Signals
Build should include the firewall, clock, reset, syscon, and OF helpers used by the driver. Runtime validation should cover exactly two children, granted and denied firewall access, invalid memory regions outside the memory map, overlapping regions, AMCR mismatch, mux and chip-select override properties, child population failure cleanup, and suspend/resume restoration of `OMM_CR` plus AMCR.
