# Research: sources/linux/include/dt-bindings/pinctrl/pads-imx8qxp.h

## Purpose

This header is the NXP/Freescale i.MX8QXP pad and mux binding catalog. It assigns numeric identifiers to i.MX8QXP pads and exposes readable macros for alternate functions across PCIe, USB, eMMC/uSDHC, Ethernet, ESAI/SPDIF, SPI, SAI, ADC, CAN, UART, QSPI, keypad, and GPIO routes.

## Important APIs/Data Structures

- `IMX8QXP_<PAD>` macros enumerate pad IDs.
- `IMX8QXP_<PAD>_<DOMAIN>_<SIGNAL>` macros emit the pad ID and mux mode used by DTS pinctrl arrays.
- Primary functions generally use mux mode `0`; alternate routes use other numeric modes such as GPIO mode `4` on many LSIO mappings.
- The file includes companion-control constants for voltage/electrical groups and conventional functional pad constants.
- `_IMX8QXP_PADS_H` is the include guard.

## Control Flow

No runtime control flow exists in the header. Device-tree preprocessing expands each selected pad macro into cells. At boot, the i.MX8QXP pinctrl driver parses those cells and programs the relevant pad mux registers or firmware-backed pad controls.

## Dependencies

- No direct include dependencies.
- Depends on the i.MX8QXP pinctrl binding and driver tables sharing the same numeric pad IDs and mux modes.
- Depends on DTS authors supplying pad-control attributes appropriate to the selected pad and board electrical design.

## Integration Points

- Included by i.MX8QXP SoC and board device trees.
- Provides the symbolic pinctrl layer for storage, networking, audio, serial, sensor, and boot-support peripherals.
- Related to other i.MX8 family pad headers, but its pad availability and numbering are QXP-specific.

## Risks

- Cross-variant similarity with i.MX8DXL and i.MX8QM increases the chance of incorrect copy-forward definitions.
- Wrong GPIO alternate modes can compile successfully while routing signals to the wrong LSIO GPIO bank.
- Control-pad constants can affect shared voltage or compensation settings rather than a single endpoint.
- ABI stability matters for out-of-tree and existing board device trees.

## Test/Build Signals

- DTB compilation for i.MX8QXP boards checks macro expansion and include paths.
- `dtbs_check` can report malformed pinctrl arrays where schemas cover them.
- Hardware testing should verify muxed peripheral operation, especially QSPI/keypad/GPIO alternatives and high-speed storage or Ethernet pads.
