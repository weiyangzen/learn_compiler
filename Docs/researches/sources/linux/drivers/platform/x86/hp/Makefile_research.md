# Research: sources/linux/drivers/platform/x86/hp/Makefile

## Purpose

This Makefile maps HP platform-driver Kconfig symbols to build artifacts. It builds the standalone HP accelerometer, HP WMI, TC1100 WMI, and the `hp-bioscfg/` subdirectory when their configuration symbols are enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_HP_ACCEL) += hp_accel.o`
- `obj-$(CONFIG_HP_WMI) += hp-wmi.o`
- `obj-$(CONFIG_TC1100_WMI) += tc1100-wmi.o`
- `obj-$(CONFIG_HP_BIOSCFG) += hp-bioscfg/`

## Control Flow

There is no runtime control flow. Kbuild expands the `obj-*` assignments according to configuration and descends into `hp-bioscfg/` for the multi-object BIOS configuration module.

## Dependencies

Dependencies are inherited from Kconfig and Kbuild. The file depends on the HP subdirectory source layout and the nested `hp-bioscfg/Makefile`.

## Integration Points

This file is included by the parent platform-x86 build. Its `hp-bioscfg/` directory handoff integrates with the nested Makefile that assembles `hp-bioscfg.o`.

## Risks

Object names must match module source names and Kconfig help text. A mismatch here breaks builds even when Kconfig is correct. The subdirectory entry is required for `HP_BIOSCFG`; omitting it would leave the nested driver unbuilt.

## Test/Build Signals

Build signals are generated object/module names: `hp_accel.o`, `hp-wmi.o`, `tc1100-wmi.o`, and the nested `hp-bioscfg.o`. A configuration matrix that enables each HP symbol independently should prove the mapping.
