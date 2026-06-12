# Research: sources/linux/drivers/watchdog/aspeed_wdt.c

## Purpose
This driver supports Aspeed BMC watchdog blocks across AST2400, AST2500, AST2600, and AST2700 variants. It handles normal watchdog service, reset mode selection, optional external reset signalling, pretimeout interrupts, boot-status reporting, and alternate-boot recovery attributes.

## Important APIs/Data Structures
`struct aspeed_wdt_config` captures SoC-specific pulse-width, IRQ, reset-status, and reset-mask details. `struct aspeed_wdt` stores the watchdog device, MMIO base, cached control word, and config pointer. Important operations are `aspeed_wdt_start()`, `aspeed_wdt_stop()`, `aspeed_wdt_ping()`, `aspeed_wdt_set_timeout()`, `aspeed_wdt_set_pretimeout()`, `aspeed_wdt_restart()`, `aspeed_wdt_irq()`, and `aspeed_wdt_update_bootstatus()`. `access_cs0` is an optional sysfs attribute for alternate-boot mapping recovery.

## Control Flow
An `arch_initcall` registers the platform driver early. Probe selects the SoC config from the OF match table, maps registers, optionally requests an IRQ and enables pretimeout reporting, initializes watchdog timeout and nowayout, builds the control word from devicetree reset/external/alternate-boot properties, normalizes already-running hardware, configures reset pulse polarity/drive/masks/duration where supported, updates and clears boot status through SCU syscon registers, optionally attaches the alternate-boot sysfs group, and registers the watchdog. Start writes reload and restart magic before enabling control bits; ping writes restart magic; restart requests a short reset.

## Dependencies
The file depends on OF matching, platform devices, MMIO, syscon regmaps, optional IRQs, kstrtox parsing for sysfs, delay helpers, and watchdog core support.

## Integration Points
It is selected by `ASPEED_WATCHDOG` and built as `aspeed_wdt.o`. Devicetree properties such as `aspeed,reset-type`, `aspeed,external-signal`, `aspeed,alt-boot`, `aspeed,ext-active-high`, `aspeed,ext-push-pull`, `aspeed,reset-mask`, and `aspeed,ext-pulse-duration` control hardware policy. Pretimeout integrates with watchdog governors via `watchdog_notify_pretimeout()`.

## Risks
SoC-specific register layouts and reset-mask widths vary, so using the wrong compatible corrupts configuration. Boot-status clearing differs between AST2400/2500 and newer SoCs. Pretimeout only exists when an IRQ is available and the config has an IRQ mask. Alternate-boot sysfs behavior is exposed only under specific status and compatible combinations.

## Test/Build Signals
Build signals include `CONFIG_ASPEED_WATCHDOG` selecting `WATCHDOG_CORE`. Runtime signals include early platform-driver registration, watchdog registration for each compatible, `WDOG_HW_RUNNING` set when control enable is already active, SCU reset-status bootstatus mapping to `WDIOF_CARDRESET`, pretimeout IRQ notification, and optional `access_cs0` sysfs group when booted from secondary flash.
