# Research: sources/linux/drivers/watchdog/Makefile

## Purpose
This Makefile maps watchdog Kconfig symbols to object files and defines the composition of the watchdog core object. It also orders watchdog driver objects by bus and architecture so probing prefers hardware devices before fallback watchdogs.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_...)` entries and the composite `watchdog-objs`. `watchdog.o` is built from `watchdog_core.o` and `watchdog_dev.o`, with optional `watchdog_pretimeout.o` and `watchdog_hrtimer_pretimeout.o`. Relevant object mappings in this subset include `acquirewdt.o`, `advantechwdt.o`, `advantech_ec_wdt.o`, `airoha_wdt.o`, `alim1535_wdt.o`, `alim7101_wdt.o`, `apple_wdt.o`, `arm_smc_wdt.o`, `armada_37xx_wdt.o`, `asm9260_wdt.o`, `aspeed_wdt.o`, `at91rm9200_wdt.o`, `at91sam9_wdt.o`, `ath79_wdt.o`, `bcm2835_wdt.o`, `bcm47xx_wdt.o`, `bcm7038_wdt.o`, and `bcm_kona_wdt.o`.

## Control Flow
Kbuild expands each `obj-$(CONFIG_SYMBOL)` according to the resolved Kconfig value. Built-in objects are linked into the kernel, module objects are built as loadable modules, and disabled symbols produce no object. The file groups ISA/PCI/USB, ARM, x86, MIPS, and other architecture drivers in an order documented as preferring hardware watchdogs before softer fallbacks.

## Dependencies
The Makefile depends on Kconfig symbols defined in `drivers/watchdog/Kconfig` and on the source files named by the object mappings. It also depends on Kbuild's composite-object syntax for `watchdog-objs` and conditional subobject syntax for optional watchdog core features.

## Integration Points
This is the build integration point for all watchdog source files in the directory. Kconfig controls whether the object is built, while the object file exports platform, PCI, ISA, miscdevice, or watchdog-core registrations that integrate at runtime.

## Risks
A missing or mismatched `obj-$(CONFIG_...)` line means a selectable driver will not build. Ordering changes can affect which legacy watchdog claims `/dev/watchdog` first. Composite core changes can accidentally drop pretimeout or hrtimer support even when Kconfig selects it.

## Test/Build Signals
Build signals include `make drivers/watchdog/` with the relevant config symbols as built-ins or modules, and object names matching the source filenames in this work item. Runtime signals are that enabled platform or bus drivers appear under their configured module names and core options add their expected subobjects.
