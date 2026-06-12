# Research: sources/linux/arch/powerpc/include/asm/mpc52xx.h

## Purpose
Defines the broad register-map and platform helper surface for Freescale MPC52xx SoCs. It covers memory map control, SDRAM, SDMA, GPIO, XLB, clock distribution, interrupt controller state, GPT timers, PM helpers, and several platform setup hooks.

## Important APIs/Data Structures
Important structures include `mpc52xx_mmap_ctl`, `mpc52xx_sdram`, `mpc52xx_sdma`, `mpc52xx_gpt`, `mpc52xx_gpio`, `mpc52xx_gpio_wkup`, `mpc52xx_xlb`, `mpc52xx_cdm`, `mpc52xx_intr`, and `mpc52xx_suspend`. Important APIs include `mpc5200_setup_xlb_arbiter()`, `mpc52xx_declare_of_platform_devices()`, `mpc52xx_map_common_devices()`, `mpc52xx_set_psc_clkdiv()`, IRQ helpers, PCI bridge/setup helpers, and PM entry/prepare/finish hooks.

## Control Flow
Runtime control flow is split among subsystem-specific consumers. Early platform code identifies the SoC variant, maps common devices, sets up clocks and IRQ routing, optional PCI bridge support, and later power-management code uses the suspend helper structures and callbacks.

## Dependencies
Dependencies include `mpc5xxx.h`, OF/platform code, suspend support, and many platform-specific source files that interpret these register maps. The header is mostly a shared hardware contract rather than executable logic.

## Integration Points
Integration points are extensive across MPC52xx board support: serial/PSC, GPIO, interrupt controller setup, PCI, PM, timer, and XLB bus tuning all depend on this file.

## Risks
Risk is typical for large SoC register headers: field-offset mistakes, stale variant assumptions, or overuse of one variant’s behavior on another. The PM and restart hooks also imply sequencing constraints that the header cannot enforce.

## Test/Build Signals
Build signals should cover multiple MPC52xx board configurations and PM support. Runtime validation should include early device mapping, IRQ setup, PSC clocking, restart paths, and suspend/resume on supported boards.
