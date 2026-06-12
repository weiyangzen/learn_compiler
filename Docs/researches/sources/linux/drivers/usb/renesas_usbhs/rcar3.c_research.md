# Research: sources/linux/drivers/usb/renesas_usbhs/rcar3.c

## Purpose

This file provides R-Car Gen3 and Gen3-with-PLL platform callbacks and driver parameters for the Renesas USBHS common driver. It controls low-power suspend state, USBHS/OTG mux selection, VBUS selection, and D3-style PLL reset/connect handling.

## Important APIs/Data Structures

The exported platform-info objects are `usbhs_rcar_gen3_plat_info` and `usbhs_rcar_gen3_with_pll_plat_info`. Callback implementations are `usbhs_rcar3_power_ctrl()` and `usbhs_rcar3_power_and_pll_ctrl()`. Local helpers `usbhs_read32()`, `usbhs_write32()`, and `usbhs_rcar3_set_ugctrl2()` access 32-bit UGCTRL registers.

Both platform-info objects set `has_usb_dmac`, `multi_clks`, and `has_new_pipe_configs`, and use `usbhs_get_id_as_gadget()` as the ID callback.

## Control Flow

Basic Gen3 power control writes `UGCTRL2` to select OTG/USB0 and VBUS behavior. On enable it sets `LPSTS.SUSPM` and waits 45-90 microseconds; on disable it clears `SUSPM`.

The PLL variant releases `UGCTRL.PLLRESET`, programs `UGCTRL2`, sets `SUSPM`, polls `UGSTS.LOCK` with a timeout, and writes `UGCTRL_CONNECT` on enable. Disable clears connect, clears `SUSPM`, and reasserts `UGCTRL_PLLRESET`.

## Dependencies

The file depends on common register helpers, 16-bit and 32-bit MMIO access, delay helpers, platform devices, and the R-Car Gen3 header declaration.

## Integration Points

`common.c` selects these platform-info objects for R-Car Gen3 compatible strings. The power callbacks are invoked by common power control during probe, hotplug, suspend/resume, and remove. Multiple clocks are acquired and controlled by `common.c` because the driver parameter sets `multi_clks`.

## Risks

The UGCTRL/UGCTRL2/UGSTS registers are 32-bit while most USBHS registers are 16-bit, so helper selection matters. The PLL lock poll does not return an error on timeout, which can hide hardware readiness failures. Fixed `UGCTRL2` values assume the intended OTG/VBUS mux selection for supported compatibles. Wrong compatible selection can program registers absent on another SoC.

## Test/Build Signals

Build validation requires `rcar3.o` linked with `common.o`. Runtime signals include successful multi-clock handling, correct `LPSTS.SUSPM` transitions, PLL lock on D3-like variants, and USBHS operation after power enable. Hardware tests should cover enable/disable cycles, runtime power transitions, suspend/resume, and both PLL and non-PLL Gen3 compatible paths.
