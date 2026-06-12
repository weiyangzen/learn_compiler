# Research: sources/linux/drivers/pinctrl/pinctrl-amd.h

## Purpose

`pinctrl-amd.h` supplies the AMD GPIO register bit definitions, controller state structures, pin descriptors, pin groups, and optional IOMUX function tables consumed by `pinctrl-amd.c`.

## Important APIs and Data Structures

- Register offsets and bit positions define per-pin debounce, trigger, wake, pull, output, and status fields plus wake status/master registers.
- `struct amd_function` describes each IOMUX function name, up to four selectable groups, and IOMUX register index.
- `struct amd_gpio` is the driver-private state shared by GPIO, pinctrl, pinconf, IRQ, and PM paths.
- `kerncz_pins[]` enumerates AMD GPIO pins by pinctrl pin number and display name.
- `kerncz_groups[]` is generated mostly by `AMD_PINCTRL_FUNC_GRP()`, creating `IMX_F0` through `IMX_F3` groups for muxable pins plus named I2C/UART groups.
- `pmx_functions[]` creates `iomux_gpio_N` functions, each pointing at four `IMX_F*` groups and an IOMUX byte index.

## Control Flow

This header has no runtime control flow by itself. Its tables define how `pinctrl-amd.c` reports groups/functions and how `amd_set_mux()` validates and writes IOMUX selections. Its bit definitions drive all register read/modify/write paths in GPIO, IRQ, pinconf, debugfs, and PM code.

## Dependencies

The file assumes pinctrl descriptors (`PINCTRL_PIN`, `PINCTRL_PINGROUP`), `GENMASK`, `BIT`, `raw_spinlock_t`, MMIO pointer types, `struct gpio_chip`, `struct pinctrl_dev`, `struct platform_device`, and `struct resource` are available through includes in the C file.

## Integration Points

`pinctrl-amd.c` includes this header directly. The static table names and enum values must remain aligned: enum `amd_functions`, `kerncz_groups[]`, and `pmx_functions[]` are coupled through generated names and group indexes.

## Risks

- The header contains large static data definitions rather than declarations, so it is intended for one C translation unit only.
- Pin numbering skips GPIO63 and stops at GPIO183; any resource-size or firmware assumptions must match this table.
- IOMUX groups are generated for pins up to 144, while `kerncz_pins[]` also includes higher GPIOs used as plain pins.
- `DB_CNTRl_MASK` uses a lowercase `l` in the macro name, making typos easy and searches less obvious.

## Test/Build Signals

Build signals are successful compilation of `pinctrl-amd.c` with this header and absence of enum/table initializer mismatches. Runtime signals are correct pin names, group counts, function names, and IOMUX writes for pins represented in the static tables.
