# Research: sources/linux/drivers/pinctrl/nxp/pinctrl-s32g2.c

## Purpose

This file is the NXP S32G2 SoC-specific pinctrl driver layer. It supplies the S32G2 pin ID namespace, pin descriptor table, memory-region pin ranges, device-tree compatible data, platform driver, and PM ops that bind the generic S32 Common Chassis core to S32G2 SIUL2 hardware.

Most logic is intentionally delegated to `pinctrl-s32cc.c`. This file's main responsibility is accuracy of SoC data and binding glue.

## Important APIs/Data Structures

`enum s32_pins` defines the S32G2 pin IDs used by the pinctrl subsystem. It includes MSCR pins for SIUL2 GPIO/pad registers and IMCR pins for input mux control, with sparse numeric ranges.

`s32_pinctrl_pads_siul2[]` is the pin descriptor table. It uses `S32_PINCTRL_PIN()` to create `struct pinctrl_pin_desc` entries from the enum constants. The table is grouped by SIUL2_0 pins, IMCR entries, SIUL2_1 pins, additional peripheral IMCR entries, and SIUL external IRQ IMCRs.

`s32_pin_ranges_siul2[]` lists the sparse pin ID ranges that correspond to platform MMIO resources: MSCR ranges and IMCR ranges. `s32_pinctrl_data` packages the descriptor table and ranges into `struct s32_pinctrl_soc_data`.

The platform match table binds `nxp,s32g2-siul2-pinctrl` to `s32_pinctrl_data`. `s32g_pinctrl_pm_ops` delegates late system sleep handling to common `s32_pinctrl_suspend()` and `s32_pinctrl_resume()`.

## Control Flow

The built-in platform driver registers through `builtin_platform_driver(s32g_pinctrl_driver)`. When a device with compatible `nxp,s32g2-siul2-pinctrl` probes, `s32g_pinctrl_probe()` retrieves the match data with `of_device_get_match_data()` and passes it to `s32_pinctrl_probe()`.

After that handoff, the common core maps resources, parses device-tree functions and groups, registers the pinctrl device, and handles all mux/config operations. During suspend and resume, the platform driver's PM ops call the common save/restore helpers through `LATE_SYSTEM_SLEEP_PM_OPS`.

## Dependencies

The file depends on Linux platform driver, OF match, module metadata, pinctrl descriptor types, and the shared S32 header. At runtime it depends on the common object providing `s32_pinctrl_probe()`, `s32_pinctrl_suspend()`, and `s32_pinctrl_resume()`.

It also depends on the platform device exposing resources in the same order as `s32_pin_ranges_siul2[]`, because the common core maps resource index to range index. Device tree must provide child function/group nodes using the common S32 parser's expected `pinmux` encoding.

## Integration Points

The key binding is `nxp,s32g2-siul2-pinctrl`. The `.data` pointer in the OF match entry is the bridge from the platform device to S32G2 static SoC data. Build integration is through `CONFIG_PINCTRL_S32G2`, which selects the common S32 core and builds this file.

The file integrates with common PM by assigning `pm_sleep_ptr(&s32g_pinctrl_pm_ops)` in the platform driver. It also suppresses bind attributes, matching an expectation that this built-in platform driver is not manually rebound through sysfs.

## Risks

The largest risk is static data correctness. The enum values, pin descriptor table, and memory ranges must match S32G2 hardware documentation and device-tree resource layout. Missing a pin descriptor prevents that pin from being exposed; listing a pin outside the correct range causes common-core register translation failures.

The sparse ranges require special care: ranges such as `0-101`, `112-122`, `144-190`, and multiple IMCR ranges imply holes. Consumers must use valid IDs only. If future S32G variants differ, reusing this data for them would be unsafe unless their SIUL2 layout is identical.

Because the driver is built in with `builtin_platform_driver`, configuration and init ordering should be considered for early pin consumers. Any unresolved common-core symbol would be a build/link failure rather than a runtime error.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_PINCTRL_S32G2=y` and successful linkage against the common S32 core. Runtime signals include platform binding to `nxp,s32g2-siul2-pinctrl`, successful common-core initialization, and a pinctrl device exposing the number of descriptors in `s32_pinctrl_pads_siul2`.

Validation should exercise representative pins from every listed MSCR and IMCR range, plus pins near range holes and boundaries. Suspend/resume testing should confirm the common PM callbacks save and restore owned S32G2 pad registers.
