# Research: sources/linux/drivers/nvmem/Kconfig

## Purpose
This Kconfig file defines the NVMEM subsystem menu, the optional sysfs interface, the layout subsystem include, and the selectable platform/provider drivers under `drivers/nvmem`.

## Important APIs/data structures
The important configuration symbols are `NVMEM`, `NVMEM_SYSFS`, and per-driver symbols such as `NVMEM_IMX_OCOTP`, `NVMEM_BRCM_NVRAM`, `NVMEM_LAN9662_OTPC`, and `NVMEM_LAYOUT_*` via the sourced layouts Kconfig. Each symbol declares dependencies, defaulting, selected helper libraries, and module naming guidance.

## Control flow
The top-level `menuconfig NVMEM` gates all provider and layout options. If enabled, `NVMEM_SYSFS` defaults to enabled when `SYSFS` exists, the layouts Kconfig is sourced, and then each driver option becomes visible only when architecture, firmware, bus, or compile-test dependencies are satisfied.

## Dependencies
Dependencies include architecture symbols (`ARCH_MXC`, `ARCH_APPLE`, `ARCH_LAYERSCAPE`, and others), bus/framework symbols (`SPMI`, `MFD_*`, `IMX_SCU`, `OPTEE`), memory mapping support (`HAS_IOMEM`), and helper selections such as `REGMAP_MMIO`, `REGMAP_SPMI`, `CRC32`, `GENERIC_NET_UTILS`, and `QCOM_SCM`.

## Integration points
The symbols here drive `drivers/nvmem/Makefile` object selection and determine which provider drivers register with the NVMEM core. The sourced `drivers/nvmem/layouts/Kconfig` controls layout parsers used by the layout bus created by `core.c` and `layouts.c`.

## Risks
Wrong dependencies can expose drivers on unsupported builds, hide useful compile-test coverage, or omit required helper libraries. Defaults tied to architecture symbols can change built-in/module composition. Because this file only configures build choices, runtime risk appears indirectly through which drivers are compiled.

## Test/build signals
Build signals are Kconfig resolution without unmet dependency warnings and correct module names from `make modules`. Useful checks include enabling `NVMEM=y`, toggling `NVMEM_SYSFS`, compile-testing selected drivers, and confirming `Makefile` object selection matches each symbol.
