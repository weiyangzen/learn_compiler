# Research: sources/linux/drivers/media/cec/platform/meson/Makefile

## Purpose
This Makefile builds Amlogic Meson AO CEC platform driver objects.

## Important APIs/Data Structures
It maps `CONFIG_CEC_MESON_AO` to `ao-cec.o` and `CONFIG_CEC_MESON_G12A_AO` to `ao-cec-g12a.o`.

## Control Flow
The parent platform Makefile always descends into `meson/`, and this file conditionally compiles the legacy AO CEC driver or the G12A AO CEC driver according to their Kconfig symbols.

## Dependencies
The file depends on Meson CEC Kconfig symbols. Those symbols select CEC core and notifier support, and the G12A variant also selects MMIO regmap support.

## Integration Points
It connects platform Kconfig entries for Meson SoCs to their implementation objects. The actual driver source files are outside this work item, so this report is limited to the build mapping present here.

## Risks
Because the parent always visits this directory, incorrect object gating here would compile Meson CEC code on unrelated configurations. New Meson CEC variants need matching Kconfig and object entries.

## Test/Build Signals
Enabling `CEC_MESON_AO` should compile `ao-cec.o`; enabling `CEC_MESON_G12A_AO` should compile `ao-cec-g12a.o`. With both symbols disabled, this directory should produce no objects.
