# Research: sources/linux/drivers/platform/x86/dell/Makefile

## Purpose
The Dell platform Makefile maps Kconfig symbols to object files and composes multi-file modules such as `alienware-wmi`, `dell-smbios`, and `dell-wmi`.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_...)` and per-module object lists. `alienware-wmi-y` always includes `alienware-wmi-base.o`, then conditionally adds `alienware-wmi-legacy.o` and `alienware-wmi-wmax.o`. `dell-smbios-y` always includes `dell-smbios-base.o`, then conditionally adds WMI and SMM backends. `dell-wmi-y` similarly composes the base and optional privacy object.

## Control Flow
Kbuild evaluates the selected configuration and emits either built-in or modular objects. Some Kconfig symbols produce standalone modules, while others add objects into an aggregate module. `CONFIG_DELL_SMO8800` builds both `dell-smo8800.o` and `dell-lis3lv02d.o`, so one feature symbol covers both the freefall misc device and the helper that instantiates an I2C accelerometer client.

## Dependencies
The Makefile relies on Kconfig to enforce subsystem dependencies. It references additional Dell files outside this work item, such as `dell_rbu.o`, `dell-uart-backlight.o`, `dell-wmi*.o`, and `dell-wmi-sysman/`, but this report only describes the listed file.

## Integration Points
This file is the bridge between Kconfig choices and the implementation files in this directory. It determines that `alienware-wmi-base.c` and the optional Alienware subdrivers share one module namespace, and that `dell-smbios-base.c` and selected backend files share one `dell-smbios` module.

## Risks
Because optional backends are linked into aggregate modules, mismatches between header stubs, Kconfig conditions, and Makefile object inclusion can become unresolved-symbol or dead-code problems. The double object build under `CONFIG_DELL_SMO8800` may surprise maintainers expecting one module per symbol.

## Test/Build Signals
Build signals are straightforward: verify `CONFIG_ALIENWARE_WMI_{LEGACY,WMAX}` and `CONFIG_DELL_SMBIOS_{WMI,SMM}` combinations produce expected object composition, and verify `CONFIG_DELL_SMO8800=m` builds both related modules.
