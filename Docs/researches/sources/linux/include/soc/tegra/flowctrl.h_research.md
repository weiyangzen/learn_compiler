# Research: sources/linux/include/soc/tegra/flowctrl.h

## Purpose

This header defines register offsets, bit fields, and helper prototypes for the Tegra flow controller, which coordinates CPU halt, WFI/WFE, resume, and suspend entry/exit behavior on older Tegra SoCs.

## Important APIs/data structures

- Register offsets: `FLOW_CTRL_HALT_CPU0_EVENTS`, `FLOW_CTRL_CPU0_CSR`, `FLOW_CTRL_HALT_CPU1_EVENTS`, and `FLOW_CTRL_CPU1_CSR`.
- Halt/resume mode bits: `FLOW_CTRL_WAITEVENT`, `FLOW_CTRL_WAIT_FOR_INTERRUPT`, `FLOW_CTRL_JTAG_RESUME`, `FLOW_CTRL_SCLK_RESUME`, and IRQ/FIQ halt masks for LIC/GIC/CPU paths.
- CSR bits: interrupt/event flags, external rail enable bits, and `FLOW_CTRL_CSR_ENABLE`.
- SoC-specific WFE/WFI bitmaps for Tegra20 and Tegra30.
- Helper APIs: `flowctrl_read_cpu_csr()`, `flowctrl_write_cpu_csr()`, `flowctrl_write_cpu_halt()`, `flowctrl_cpu_suspend_enter()`, and `flowctrl_cpu_suspend_exit()`.

## Control flow

Low-level suspend or CPU-management code programs a CPU's halt event register to wait for an event or interrupt, updates the CPU CSR, then enters a low-power path. The suspend enter/exit helpers encapsulate the required flow-controller changes around CPU suspend. Reads of the CPU CSR expose pending event/interrupt state and flow-controller enable state.

## Dependencies

The header is assembly-aware: constants are available to assembly users, while C prototypes are hidden under `!__ASSEMBLY__`. Real helpers require `CONFIG_SOC_TEGRA_FLOWCTRL`; otherwise C callers get zero/no-op stubs.

## Integration points

It integrates with Tegra ARM suspend, CPU hotplug, and cpuidle code that must coordinate CPU halt and resume conditions with hardware. The constants are also usable from low-level assembly paths that cannot include regular C declarations.

## Risks

The register bit layout differs across Tegra generations, so using Tegra20 WFE/WFI masks on Tegra30-style hardware, or vice versa, can break idle and resume behavior. The no-op stubs allow callers to build but make suspend control ineffective when the flow-controller driver is absent. Low-level callers must handle CPU IDs carefully because the offset scheme is CPU-indexed.

## Test/build signals

Build signals include ARM Tegra configurations with and without `CONFIG_SOC_TEGRA_FLOWCTRL`, including assembly users of the register constants. Runtime signals include successful CPU suspend/resume, CPU hotplug, and interrupt wake from WFI/WFE states without stuck CPU halt events or missed resume signals.
