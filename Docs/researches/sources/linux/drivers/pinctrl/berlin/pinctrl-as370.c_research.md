# Research: sources/linux/drivers/pinctrl/berlin/pinctrl-as370.c

## Purpose
This file defines Synaptics AS370 pinmux descriptor data and a platform driver that uses the Berlin common core with a directly mapped MMIO regmap. It covers AS370 audio, NAND, SPI, USB, I2C, JTAG, PWM, UART, I2S, and SD0 mux groups.

## Important APIs/Data Structures
`as370_soc_pinctrl_groups[]` is the main `struct berlin_desc_group` table. `as370_soc_pinctrl_data` wraps it as `struct berlin_pinctrl_desc`. `as370_pinctrl_match[]` maps `syna,as370-soc-pinctrl` to that descriptor. The probe builds a `regmap_config` and calls `berlin_pinctrl_probe_regmap()`.

## Control Flow
Probe reads match data, allocates a regmap configuration, maps resource 0, sets 32-bit register/value widths, stride 4, and `max_register` from the resource size, creates an MMIO regmap, and delegates to the common Berlin probe-regmap helper. The driver is registered with `builtin_platform_driver()`.

## Dependencies
The file depends on the common Berlin descriptor/probe API, OF matching, platform MMIO resource helpers, and regmap MMIO support. Kconfig selects it via `CONFIG_PINCTRL_AS370`.

## Integration Points
Device-tree nodes using `syna,as370-soc-pinctrl` bind to this driver. The descriptor names become pinctrl state group/function names. The direct regmap integration path is shared with BG4CT but uses AS370-specific descriptors.

## Risks
The large descriptor table is hardware data; incorrect mux values or bit positions can misroute pins. The probe's regmap `max_register` is based on resource size, so an incorrect resource can constrain or overexpose register access. Because this driver does not use a parent syscon, the node must provide a valid MMIO resource.

## Test/Build Signals
Build with `CONFIG_PINCTRL_AS370` should compile `pinctrl-as370.o` and `berlin.o`. Runtime signals are successful probe for `syna,as370-soc-pinctrl`, regmap creation without MMIO errors, and successful pinctrl state application for representative AS370 peripheral groups.
