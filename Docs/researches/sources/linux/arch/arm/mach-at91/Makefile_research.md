# Research: sources/linux/arch/arm/mach-at91/Makefile

## Purpose
- Controls which ARM library or machine-support objects are compiled into this directory based on `CONFIG_*` settings.

## Important APIs/Data Structures
- Important build mappings include obj-$(CONFIG_SOC_AT91RM9200)	+= at91rm9200.o; obj-$(CONFIG_SOC_AT91SAM9)	+= at91sam9.o; obj-$(CONFIG_SOC_SAM9X60)	+= sam9x60.o; obj-$(CONFIG_SOC_SAM9X7)	+= sam9x7.o; obj-$(CONFIG_SOC_SAMA5)		+= sama5.o sam_secure.o; obj-$(CONFIG_SOC_SAMA7)		+= sama7.o; obj-$(CONFIG_SOC_SAMV7)		+= samv7.o; obj-$(CONFIG_ATMEL_PM)		+= pm.o pm_suspend.o; CFLAGS_pm.o += -DDEBUG.

## Control Flow
- The kernel build reads these variable assignments during directory traversal and adds the selected objects to `built-in.a` or the local object list.

## Dependencies
- Object selection is conditional on symbols such as CONFIG_SOC_AT91RM9200, CONFIG_SOC_AT91SAM9, CONFIG_SOC_SAM9X60, CONFIG_SOC_SAM9X7, CONFIG_SOC_SAMA5, CONFIG_SOC_SAMA7, CONFIG_SOC_SAMV7, CONFIG_ATMEL_PM, CONFIG_PM_DEBUG.

## Integration Points
- This file is the integration point between architecture Kconfig choices and the actual low-level code linked into the ARM kernel image.

## Risks
- A wrong object list, missing generated-header dependency, or mis-scoped `CONFIG_*` guard changes the linked ABI even though the source files themselves stay untouched.

## Test/Build Signals
- Build signals are the `obj-*` and `lib-*` lines, plus any explicit generated-header prerequisites or compiler-flag overrides declared here.
