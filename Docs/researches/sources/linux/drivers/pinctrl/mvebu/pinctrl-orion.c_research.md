# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-orion.c

## Purpose

This file implements pinctrl support for Marvell Orion SoCs using the MVEBU core. It covers MPP pins 0-19 and handles Orion's split register layout, where pins 0-15 are in consecutive registers and pins 16-19 are controlled from a separate high-MPP resource.

## Important APIs/data structures

- Global bases `mpp_base` and `high_mpp_base` point to the two MPP register regions.
- `orion_mpp_ctrl_get()` and `orion_mpp_ctrl_set()` implement custom mux field access for the split layout.
- Macro `V(f5181, f5182, f5281)` and `enum orion_variant` encode feature masks for 88F5181, 88F5182, and 88F5281.
- `orion_mpp_modes[]` describes PCI/PCIe, GPIO, NAND, SATA, GE, and UART1 mux functions with variant filtering.
- `orion_mpp_controls[]` defines one custom control over MPP 0-19.
- Variant-specific `mvebu_pinctrl_soc_info` structures provide GPIO range differences.
- `orion_pinctrl_probe()` maps both resources and calls `mvebu_pinctrl_probe()`.

## Control flow

The platform match table returns one of the static SoC info structures. Probe stores it in platform data, maps resource 0 as the low MPP base and resource 1 as the high MPP base, then invokes the MVEBU core directly. During mux operations, pins below 16 are read or written through `mpp_base + off`; pins 16-19 use `high_mpp_base` with the shift still computed from the pin id modulo 8.

## Dependencies

The file depends on platform resources, OF/property matching, MMIO access, and the MVEBU core. It includes clk headers but does not manage a clock. Runtime operation requires two memory resources, not the single-resource layout expected by `mvebu_pinctrl_simple_mmio_probe()`.

## Integration points

DT compatible strings include `marvell,88f5181-pinctrl`, `marvell,88f5181l-pinctrl`, `marvell,88f5182-pinctrl`, and `marvell,88f5281-pinctrl`. Consumers use the shared MVEBU DT mapping properties. GPIO range exposure differs by variant: 88F5182 exposes 19 GPIOs, while 88F5181 and 88F5281 expose 16.

## Risks

The custom high-register accessor must match Orion's unusual hardware layout; an incorrect resource order causes pins 16-19 to be misconfigured. Some mux values differ by variant for the same pin, so variant masks are critical. Global base pointers make multiple instances unsafe. There is a style oddity in the `if/else` brace placement, but behavior is straightforward.

## Test/build signals

Build signals include successful custom control callback binding through `MPP_FUNC_CTRL(0, 19, NULL, orion_mpp_ctrl)`. Runtime signals include successful mapping of both resources, correct mux reads/writes for pins below and above 16, variant-filtered availability for SATA/NAND/UART1 functions, and expected GPIO ranges for each compatible.
