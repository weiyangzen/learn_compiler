# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_tegra.c

## Purpose
`ci_hdrc_tegra.c` is the NVIDIA Tegra ChipIdea glue driver. It handles Tegra-specific resets, PHY and clock sequencing, runtime PM, host reset quirks, TX FIFO tuning, low-power-mode restrictions, and child `ci_hdrc` registration.

## Important APIs/Data Structures
`struct tegra_usb` stores platform data, child device, SoC info, legacy USB PHY, clock, and double-reset flag. `struct tegra_usb_soc_info` stores platform flags, TX FIFO threshold, and default DR mode. Key callbacks include `tegra_usb_probe`, `tegra_usb_remove`, runtime PM callbacks, `tegra_usb_reset_controller`, `tegra_usb_notify_event`, `tegra_ehci_hub_control`, and `tegra_usb_enter_lpm`.

## Control Flow
Probe matches SoC data, obtains USB PHY and clock, initializes OPP/runtime PM, resumes the parent, resets the controller, initializes the PHY before touching controller registers, fills ChipIdea platform data, disables runtime PM support for ULPI mode, and adds the core child. Host hub control can intercept port reset and perform an internal double reset when required. Runtime PM simply gates the clock.

## Dependencies
Dependencies include Tegra common OPP initialization, reset controls, OF, legacy USB PHY, clocks, runtime PM, EHCI internals, and ChipIdea core/platform data. The glue depends on PHY drivers to handle clock gating safely.

## Integration Points
The generic core calls `notify_event` on controller reset; Tegra then disables TDI PHY LPM in EHCI and writes TX fill tuning. The core also calls `enter_lpm`, which Tegra overrides to avoid direct register access while AHB clocks may be gated. Hub control is passed through platform data for host-specific port reset behavior.

## Risks
The driver explicitly avoids touching ChipIdea registers before PHY init because doing so can hang the CPU on Tegra. Reset handling depends on device tree carrying the correct PHY/reset links. The double-reset path temporarily drops the EHCI lock and disables interrupts, so lock/IRQ restoration is critical.

## Test/Build Signals
Build requires Tegra SoC helpers, EHCI internals, and ChipIdea core. Runtime signals include successful runtime resume/clock enable, PHY initialization before child probe, reliable port reset on USB1 with `nvidia,needs-double-reset`, and suspend/resume without register access hangs.
