# Research: sources/linux/drivers/pci/controller/dwc/pcie-intel-gw.c

## Purpose
This file implements the Intel Gateway/LGM DesignWare PCIe Root Complex driver. It performs app-register LTSSM control, PHY/core clock/reset sequencing, endpoint reset timing, integrated interrupt enable/clear, N_FTS tuning by maximum speed, link setup, and noirq suspend/resume.

## Important APIs/data structures
`struct intel_pcie` embeds `struct dw_pcie` and stores app MMIO, endpoint reset GPIO, reset interval, core clock/reset, and PHY. Helper APIs include `intel_pcie_host_setup()`, `intel_pcie_wait_l2()`, `intel_pcie_turn_off()`, `intel_pcie_link_setup()`, and `intel_pcie_init_n_fts()`. The DWC host init callback is `intel_pcie_rc_init()`.

## Control flow
Probe allocates state, marks parent DT ranges as authoritative, gets the core clock/reset, reset interval, app resource, and PHY, initializes the endpoint reset GPIO, assigns DWC host ops, and calls `dw_pcie_host_init()`. The host init callback asserts core and endpoint resets, initializes the PHY, deasserts core reset, enables the core clock, sets iATU base, disables LTSSM, clears link disable/ASPM control bits, tunes N_FTS, calls `dw_pcie_setup_rc()`, enables upconfiguration, releases endpoint reset, enables LTSSM, waits for link, and enables app interrupts.

Suspend disables interrupts, requests L2 for Gen3+ links, exits PHY, and disables the core clock. Resume reruns host setup.

## Dependencies
The driver depends on DWC host setup/link helpers, Linux PHY, clocks, resets, GPIO descriptors, property APIs, MMIO polling, and PCI register definitions.

## Integration points
It matches `intel,lgm-pcie` and registers as a built-in platform driver. Unlike most DWC host drivers, its host callback calls `dw_pcie_setup_rc()` directly instead of relying only on generic sequencing.

## Risks
The app interrupt mask covers many integrated events, but no handler is registered here; this path mainly enables hardware delivery for the core. L2 entry is required only for Gen3+ but can timeout. Reset polarity uses `GPIOD_OUT_LOW` with assert setting the GPIO high, so DT polarity must be correct.

## Test/build signals
Build signals include `builtin_platform_driver(intel_pcie_driver)`. Runtime signals include successful PHY/clock/reset setup, DWC RC setup, link-up after LTSSM enable, app interrupt enable, L2 entry on suspend, and successful resume through host reinitialization.
