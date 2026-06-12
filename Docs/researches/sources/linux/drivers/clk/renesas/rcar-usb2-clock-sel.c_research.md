# Research: sources/linux/drivers/clk/renesas/rcar-usb2-clock-sel.c

## Purpose

This file implements the Renesas R-Car Gen3 USB2 clock selector as a small platform clock driver. Although the hardware behaves like a mux between internal and external USB clocking sources, the driver exposes it as a simple gate so existing EHCI/OHCI consumers can enable or disable the clock without needing parent-switch support.

## Important APIs/Data Structures

- `struct usb2_clock_sel_priv` stores the MMIO base, exported `clk_hw`, bulk clock handles for `"ehci_ohci"` and `"hs-usb-if"`, the shared reset array, and booleans describing whether `usb_extal` or `usb_xtal` are present.
- `usb2_clock_sel_enable_extal_only()` and `usb2_clock_sel_disable_extal_only()` program `USB20_CLKSET0` and the `CLKSET0_EXTAL_ONLY` bit pattern when the hardware must run from external-only clocking.
- `usb2_clock_sel_enable()` and `usb2_clock_sel_disable()` are the exported `clk_ops`. They sequence reset deassert/assert around bulk clock prepare/enable and MMIO writes.
- `rcar_usb2_clock_sel_probe()` is the main integration point with the common clock framework, runtime PM, reset control, and the OF clock provider API.

## Control Flow

- Probe allocates `usb2_clock_sel_priv`, maps the single register resource, fetches the two dependent clocks, and acquires the shared reset array.
- Probe then samples optional `usb_extal` and `usb_xtal` providers by temporarily enabling them and checking `clk_get_rate()`. If neither source exists, the driver refuses to bind.
- After enabling runtime PM, probe registers one clock named `rcar_usb2_clock_sel` through `devm_clk_hw_register()` and exposes it with `of_clk_add_hw_provider()`.
- Clock enable first deasserts reset, then enables the dependent clocks, then switches the register into external-only mode when `usb_extal` exists and `usb_xtal` does not.
- Clock disable reverses that sequence: clear external-only mode when required, disable/unprepare the bulk clocks, then assert reset.
- Suspend and resume do not unregister anything; they only toggle the external-only register state and balance runtime PM references.

## Dependencies

- Common clock framework APIs from `<linux/clk.h>` and `<linux/clk-provider.h>`.
- Runtime PM and system PM via `<linux/pm.h>` and `<linux/pm_runtime.h>`.
- Shared reset lines via `<linux/reset.h>`.
- Device tree clock-provider registration with `of_clk_add_hw_provider()`.
- Register access uses `readw()` and `writew()` against the single mapped resource.

## Integration Points

- Binds to DT nodes compatible with `"renesas,rcar-gen3-usb2-clock-sel"`.
- Supplies one OF clock provider consumed by USB host or PHY-side blocks that only need gate semantics.
- Depends on external clock names `"usb_extal"` and `"usb_xtal"` plus bulk clocks `"ehci_ohci"` and `"hs-usb-if"` being described correctly in firmware.
- Shares reset control with surrounding USB IP through `devm_reset_control_array_get_shared()`.

## Risks

- The driver intentionally models mux hardware as a gate. That keeps legacy consumers working, but it hides parent-selection semantics from the CCF and assumes no caller needs explicit `clk_set_parent()`.
- `pm_runtime_get_sync()` in probe and resume is not checked for negative return values, so PM failures could leave the device partially initialized.
- External-only mode is keyed off the presence and rate of optional external clocks. Incorrect firmware clock wiring can silently push the hardware into the wrong mode.
- Disable paths assert reset unconditionally, so consumers must tolerate a full reset whenever the clock is gated off.

## Test/Build Signals

- Build signal: the file is a builtin platform driver (`builtin_platform_driver`) and must compile cleanly with clock, PM, and reset APIs enabled for the target kernel configuration.
- DT binding signal: successful probe requires the register resource, reset array, and dependent clock names to resolve.
- Runtime signal: enabling the exported clock should deassert reset, enable the two bulk clocks, and, on extal-only systems, leave `USB20_CLKSET0` at `CLKSET0_EXTAL_ONLY`.
- PM signal: suspend should clear extal-only mode before `pm_runtime_put()`, and resume should reacquire PM state and restore the mode.
