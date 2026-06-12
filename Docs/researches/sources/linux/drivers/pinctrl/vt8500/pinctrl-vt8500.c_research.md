# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-vt8500.c

## Purpose
This file provides the VIA VT8500 SoC-specific pinctrl data. It describes GPIO bank register offsets, pin numbers, pin names, group names, and a platform-driver probe wrapper that delegates to the shared WMT pinctrl core.

## Important APIs/Data Structures
`vt8500_banks[]` is an array of `struct wmt_pinctrl_bank_registers` initialized with `WMT_PINCTRL_BANK()`. The source comments state that external GPIOs must remain in bank 0 and that bank ordering must not change because it defines pin numbering.

`WMT_PIN_*` macros assign stable pin numbers through `WMT_PIN(bank, bit)`. `vt8500_pins[]` maps those numbers to Linux pinctrl names with `PINCTRL_PIN()`. `vt8500_groups[]` is a parallel list of group names and must match the order of `vt8500_pins[]`.

The probe allocates `struct wmt_pinctrl_data`, fills bank, pin, and group pointers/counts, then calls `wmt_pinctrl_probe(pdev, data)`.

## Control Flow
The built-in platform driver matches `via,vt8500-pinctrl`. Probe allocates the WMT data structure with devm allocation, populates it from static arrays, and hands control to the shared WMT pinctrl implementation. The shared core then owns registration and runtime pinctrl operations.

## Dependencies
This file depends on Linux IO/init/pinctrl/platform/slab headers and the local `pinctrl-wmt.h` interface. Runtime behavior depends on the shared WMT core, which is built through `CONFIG_PINCTRL_WMT`.

## Integration Points
Device tree binds the driver with `via,vt8500-pinctrl`. The pin and group names cover external GPIO, UART, SPI, SD/MMC, MemoryStick, I2C, MII Ethernet, serial EEPROM, IDE, video input/output, transport-stream, LCD, and NAND-related signals.

## Risks
The bank and group ordering comments describe real ABI risk: reordering banks changes pin numbers, and reordering group names away from `vt8500_pins[]` breaks name-to-pin mapping. The file has no local validation that `npins == ngroups`; it relies on table discipline and the common WMT core.

## Test/Build Signals
Build checks should compile this file with `CONFIG_PINCTRL_VT8500` and common WMT support. Runtime checks should verify binding to `pinctrl-vt8500`, the expected external GPIO numbering, matching pin/group counts, and correct availability of the broad VT8500 peripheral signal set.
