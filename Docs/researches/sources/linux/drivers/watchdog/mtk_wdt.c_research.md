# Research: sources/linux/drivers/watchdog/mtk_wdt.c

## Purpose
This file implements the main MediaTek watchdog and TOPRGU reset-controller driver for many MediaTek SoCs. It controls watchdog start/stop/ping, optional pretimeout interrupts, system restart, external reset behavior, and software-controlled subsystem resets through the watchdog reset-generation unit.

## Important APIs/data structures
`struct mtk_wdt_dev` embeds `watchdog_device`, MMIO base, spinlock, `reset_controller_dev`, and SoC feature flags. `struct mtk_wdt_data` provides per-compatible reset count and optional `WDT_SWSYSRST_EN` support. `mtk_wdt_ops` provides watchdog callbacks, including `.set_pretimeout` and `.restart`. `toprgu_reset_ops` implements reset-controller assert, deassert, and reset.

## Control flow
Probe maps MMIO, optionally requests a bark IRQ for pretimeout support, initializes watchdog limits, nowayout, restart priority, and bootloader-running state, registers the watchdog, then registers a reset controller when match data is present. Start programs timeout, configures IRQ/dual mode if pretimeout is enabled, applies device-tree reset mode flags, and sets enable with the required key. Stop clears enable. Ping writes the reload key. Pretimeout toggles dual/IRQ mode and reprograms length. Restart disables IRQ mode and repeatedly writes the software-reset key. Reset-controller operations update `WDT_SWSYSRST` under a spinlock and optionally gate software reset control through `WDT_SWSYSRST_EN`.

## Dependencies
It depends on OF match data, MMIO, interrupt handling, watchdog core, reset-controller framework, spinlocks, MediaTek reset binding headers, and optional sleep PM.

## Integration points
The driver binds many compatibles from `mediatek,mt2712-wdt` through `mediatek,mt8195-wdt`. It exposes both `/dev/watchdog` behavior and reset-controller provider behavior from the same hardware node. Device-tree booleans `mediatek,disable-extrst` and `mediatek,reset-by-toprgu` modify reset signaling.

## Risks
Watchdog length uses a 32 kHz tick formula and halves pretimeout in dual mode, so callers must understand that requested pretimeout is represented as half the timeout. Register writes require key bits; missing key composition silently fails on hardware. Shared TOPRGU reset writes need strict locking because unrelated reset lines share one register. Probe registers the watchdog before reading the two reset behavior booleans, so a watchdog started very early may not yet reflect those properties.

## Test/build signals
Build signals include reset binding availability and reset-controller linkage. Runtime signals include successful pretimeout IRQ notifications, restart behavior, reset-controller consumers asserting/deasserting valid IDs, correct handling of bootloader-enabled watchdogs, and suspend/resume restarting only active watchdogs.
