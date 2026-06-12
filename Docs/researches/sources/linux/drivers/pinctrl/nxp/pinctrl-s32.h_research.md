# Research: sources/linux/drivers/pinctrl/nxp/pinctrl-s32.h

## Purpose

This header defines the shared interface between the NXP S32 Common Chassis pinctrl core and SoC-specific S32 pinctrl data drivers. It declares the data structures used by SoC drivers to describe pins and memory-region ranges, plus the probe and power-management entry points implemented by the common core.

In this subset, `pinctrl-s32g2.c` provides a `struct s32_pinctrl_soc_data` and calls `s32_pinctrl_probe()`, while `pinctrl-s32cc.c` consumes these definitions to register the pinctrl device and implement mux/config operations.

## Important APIs/Data Structures

`struct s32_pin_group` extends generic `struct pingroup` data with a `pin_sss` array. The generic group data contains the group name and pins; `pin_sss` stores the source signal select value to write for each corresponding pin.

`struct s32_pin_range` describes a contiguous pin ID range backed by one MMIO/regmap region. The common core uses these ranges to translate sparse pin IDs into per-region register offsets.

`struct s32_pinctrl_soc_data` is the SoC driver's static contract with the common core. It provides the pin descriptors, pin count, memory-region pin ranges, and memory-region count.

`struct s32_pinctrl_soc_info` is a runtime-expanded view that adds parsed groups, functions, group count, function count, and parse progress to the static SoC data.

The header also defines `S32_PINCTRL_PIN(pin)`, `S32_PIN_RANGE(_start, _end)`, and declares `s32_pinctrl_probe()`, `s32_pinctrl_resume()`, and `s32_pinctrl_suspend()`.

## Control Flow

The header has no runtime control flow. Its declarations enable this flow across files: the SoC driver matches a device, obtains its `s32_pinctrl_soc_data`, and calls `s32_pinctrl_probe()`. The common core then parses device-tree functions/groups into `s32_pinctrl_soc_info`, maps MMIO regions according to `s32_pin_range`, and registers the Linux pinctrl device.

During system sleep, the SoC driver references the declared suspend/resume helpers in its `dev_pm_ops`, while the common core implements the actual save/restore.

## Dependencies

The structures use pinctrl core types such as `struct pingroup`, `struct pinfunction`, and `struct pinctrl_pin_desc`, which are expected to be visible through the including C files' pinctrl headers. It forward-declares `struct platform_device` for the probe API.

The header depends on the SoC-specific source providing valid pin descriptors and memory ranges, and on the common source enforcing those contracts.

## Integration Points

The primary integration point is the boundary between `pinctrl-s32g2.c` and `pinctrl-s32cc.c`. `S32_PINCTRL_PIN()` is used by the SoC data file to construct pin descriptors from enum constants. `S32_PIN_RANGE()` is used to define the sparse S32G2 MSCR/IMCR ranges that map platform resources to pin IDs.

The exported function declarations are the only common-core entry points needed by the S32G2 platform driver in this subset.

## Risks

The header encodes a positional relationship between `mem_pin_ranges` and platform MMIO resources: range index `i` corresponds to resource `i` in the common probe path. If a SoC data file lists ranges in a different order than the device resources, register accesses target the wrong block.

`struct s32_pin_group` requires `data.pins` and `pin_sss` arrays to have matching lengths. The common parser allocates both from the same `pinmux` property, so this is safe for parsed groups, but any future static groups must preserve that invariant.

## Test/Build Signals

Compile success of both `pinctrl-s32cc.c` and `pinctrl-s32g2.c` is the main header-level signal. The common core should see the same structure layout and function prototypes as the SoC file. Runtime validation should confirm that SoC pin IDs in `S32_PINCTRL_PIN()` and ranges from `S32_PIN_RANGE()` map to valid resources and that suspend/resume callbacks link and execute when power management is enabled.
