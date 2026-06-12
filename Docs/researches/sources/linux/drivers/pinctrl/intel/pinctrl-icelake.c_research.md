# Research: sources/linux/drivers/pinctrl/intel/pinctrl-icelake.c

## Purpose

This file provides Intel Ice Lake PCH pinctrl/GPIO descriptions for two variants: Ice Lake-LP and Ice Lake-N. It feeds variant-specific pin, pad group, community, and optional mux group/function data into the common Intel pinctrl core.

## Important APIs/Data Structures

- `ICL_LP_*` and `ICL_N_*` macros define register offsets. Both variants use PAD_OWN `0x020`, PADCFGLOCK `0x080`, and HOSTSW_OWN `0x0b0`, but Ice Lake-LP uses GPI_IE `0x110` while Ice Lake-N uses GPI_IE `0x120`.
- `icllp_pins` and `icllp_communities` describe the LP pin layout with GPP_G/B/A/H/D/F, vGPIO, GPP_C/E/R/S, HVCMOS, JTAG, and SPI groups.
- `icllp_groups` and `icllp_functions` provide muxing for SPI0/1/2, I2C0-4, and UART0-2, including per-pin SPI mode arrays.
- `icln_pins` and `icln_communities` describe Ice Lake-N with a different pin ordering and GPIO base layout.
- `icln_soc_data` lacks explicit mux functions, while `icllp_soc_data` includes them.

## Control Flow

The ACPI match table maps `INT3455` to Ice Lake-LP and `INT34C3` to Ice Lake-N. The platform driver uses `intel_pinctrl_probe_by_hid`, so match data directly chooses the SoC descriptor. The generic core handles MMIO resource mapping, capability discovery, pinctrl registration, GPIO setup, IRQ setup, and PM context.

## Dependencies

The file depends on `pinctrl-intel.h` and imports `PINCTRL_INTEL`. It also depends on ACPI match data being correct for variant selection and on platform resources matching the community BAR numbers.

## Integration Points

Pinmux consumers on Ice Lake-LP can request named groups/functions defined in this file. GPIO consumers use ranges derived from explicit GPP tables. Some pad groups use `INTEL_GPIO_BASE_NOMAP` for SPI/HVCMOS/JTAG or `INTEL_GPIO_BASE_ZERO` for GPP_G on Ice Lake-N, which directly affects whether gpiolib exposes those pads.

## Risks

Variant confusion is the main risk: Ice Lake-LP and Ice Lake-N have different pin lists, GPP boundaries, and interrupt-enable offsets. A wrong ACPI HID mapping would produce incorrect register access and GPIO numbering. Non-GPIO pad groups intentionally use `INTEL_GPIO_BASE_NOMAP`; changing those could expose pads that should not be generic GPIOs. Per-pin SPI mode arrays are sensitive because individual pads in one SPI group use different mux modes.

## Test/Build Signals

Build should validate both ACPI IDs and the shared Intel namespace import. Runtime tests should bind both HIDs on suitable hardware or emulation, verify LP exposes mux functions while N is GPIO-descriptor oriented, confirm GPIO ranges omit NOMAP groups, exercise representative SPI/I2C/UART mux changes on LP, and verify IRQ mask/status paths use the correct GPI_IE offset for each variant.
