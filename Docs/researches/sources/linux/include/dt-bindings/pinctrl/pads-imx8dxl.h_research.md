# Research: sources/linux/include/dt-bindings/pinctrl/pads-imx8dxl.h

## Purpose

This header is the NXP i.MX8DXL pad binding catalog. It assigns stable numeric IDs to i.MX8DXL pads and defines symbolic mux tuples for the alternate functions available on those pads. It is used by device trees to configure pinctrl states for PCIe, USB, eMMC/uSDHC, Ethernet, SPI, UART, ADC, CAN, audio, camera, QSPI, and system-control pads.

## Important APIs/Data Structures

- `IMX8DXL_<PAD>` constants in the first section assign numeric pin IDs.
- `IMX8DXL_<PAD>_<SUBSYSTEM>_<SIGNAL>` macros in the mux section expand to two device-tree cells: the pad ID followed by a mux value.
- Mux values are small integers, with `0` commonly selecting the primary pad function and higher values selecting GPIO or alternate peripheral routes.
- `COMP_CTL` and `CTL` entries model companion control pads and analog/control settings, not only ordinary GPIO-capable pads.
- The public API is entirely macro-based and protected by `_IMX8DXL_PADS_H`.

## Control Flow

There is no runtime control flow. When a DTS file references an i.MX8DXL pad macro, the preprocessor emits the pad ID and mux mode cells. The i.MX pinctrl driver consumes those cells from the DTB during probe and state selection.

## Dependencies

- No direct include dependencies.
- Depends semantically on the i.MX8DXL pinctrl binding, SCU/pad control model, and driver tables matching the pad IDs and mux modes.
- Relies on DTS consumers passing additional pad-control configuration cells where required by the binding.

## Integration Points

- Included by i.MX8DXL SoC and board device trees.
- Integrates with peripheral device nodes through named pinctrl states such as default, sleep, or high-speed modes.
- Connects NXP pad naming from SoC reference material to Linux device-tree pinctrl cells.

## Risks

- Pad ID order is significant; shifting a value can break every later macro even if names remain unchanged.
- Some pad macros represent control pads rather than external pins, so misuse can alter electrical domains instead of simple muxing.
- The macro format emits multiple cells, making manual review of generated DTS output important when adding new entries.
- i.MX8DXL is closely related to other i.MX8 variants, so copying constants from QXP/QM without checking DXL-specific availability can introduce invalid muxes.

## Test/Build Signals

- Building i.MX8DXL DTBs catches undefined macros and malformed macro expansion.
- `dtbs_check` can validate pinctrl property shape if the relevant schema is present.
- Hardware validation should exercise each configured peripheral and any voltage/control pads referenced by board DTS files.
