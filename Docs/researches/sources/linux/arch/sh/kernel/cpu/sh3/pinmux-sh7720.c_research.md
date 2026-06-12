# Research: sources/linux/arch/sh/kernel/cpu/sh3/pinmux-sh7720.c

## Purpose
This file registers the SH7720 pin-function controller (PFC) resource block with the SH pinctrl framework during early architecture init.

## Important APIs/data structures
- `sh7720_pfc_resources[]`: the MMIO resource window for the PFC block.
- `plat_pinmux_setup()`: init function that calls `sh_pfc_register()` with the device name `pfc-sh7720`.
- `arch_initcall(plat_pinmux_setup)`: ensures registration occurs during architecture initialization.

## Control flow
- At initcall time, `plat_pinmux_setup()` invokes `sh_pfc_register()` with the static resource array and its size.
- There is no other logic; if registration succeeds, the pinmux device becomes available to GPIOLIB/pinctrl consumers.

## Dependencies
- SH pin-function controller support and the `sh_pfc_register()` API.
- Correct SH7720 PFC MMIO resource definitions.
- Build-time selection through the SH-3 backend makefile and `CONFIG_GPIOLIB`.

## Integration points
- Complements `setup-sh7720.c`, which registers the platform devices that depend on the right pins being muxed later.
- Provides the `pfc-sh7720` registration expected by SH pinctrl/gpio infrastructure.
- Active only on SH7720 configurations that include GPIOLIB.

## Risks
- A wrong MMIO window prevents the entire pinmux block from registering.
- Because this file is tiny, naming/resource mistakes are more likely than control-flow bugs.
- Probe-order assumptions with consumers may matter if a driver expects pinctrl to be ready early.

## Test/build signals
- Build signal is successful compilation only when SH7720 pinmux support is selected.
- Boot signal is successful `sh_pfc_register()` and later GPIO/pinmux consumer probes.
- Missing pins, broken GPIO, or peripheral mux failures can trace back here.

