# Research: sources/linux/drivers/watchdog/sama5d4_wdt.c

## Purpose
This watchdog-core driver supports Atmel/Microchip SAMA5D4, SAM9X60, and SAMA7G5 watchdog timers. It handles legacy and SAM9X60 register differences, optional software-reset IRQ mode, protected write timing, timeout setup, and suspend/resume.

## Important APIs/Data Structures
- `struct sama5d4_wdt` embeds `watchdog_device` and stores MMIO base, mode/interrupt register shadows, last ping jiffies, `need_irq`, and SAM9X60 support flag.
- `WDT_SEC2TICKS()` converts seconds to hardware ticks.
- `wdt_write()` and `wdt_write_nosleep()` enforce the required delay after watchdog restart writes.
- `of_sama5d4_wdt_init()` parses DT properties `atmel,watchdog-type`, `atmel,idle-halt`, and `atmel,dbg-halt`.
- `sama5d4_wdt_irq_handler()` performs emergency restart in software mode.

## Control Flow
Probe allocates state, initializes watchdog defaults/bounds, detects SAM9X60/SAMA7G5 compatibles, maps registers, parses DT mode, optionally requests an IRQ for software watchdog mode, initializes timeout from module parameter/DT, detects whether the watchdog is already enabled, runs hardware initialization, sets nowayout and stop-on-unregister, registers with watchdog core, and saves drvdata. Start clears the disable bit and enables interrupts where applicable. Stop sets the disable bit and disables interrupts on SAM9X60. Ping writes the restart key. Set-timeout updates WLR on SAM9X60 or WDV in MR on older hardware, respecting the rule that WDDIS must be clear for WDV/WDD updates. Suspend stops active watchdogs; resume reinitializes registers and restarts if active.

## Dependencies
- Shared header `at91sam9_wdt.h` for register fields.
- OF compatibles `atmel,sama5d4-wdt`, `microchip,sam9x60-wdt`, and `microchip,sama7g5-wdt`.
- Optional IRQ for software watchdog mode.
- Watchdog core and PM sleep support.

## Integration Points
The driver registers a watchdog-core device with timeout, magic close, keepalive, and stop-on-unregister. DT can choose reset mode versus software interrupt mode. Software mode routes watchdog expiry to `emergency_restart()` through the IRQ handler.

## Risks
- Writes to WDT_CR/WDT_MR have strict slow-clock timing; changes must preserve `last_ping` delay handling.
- Updating legacy timeout while disabled is deferred because WDDIS prevents WDV/WDD modification.
- Resume reinitializes MR and may ping the watchdog as noted by the source FIXME.
- Software mode depends on a valid IRQ; if IRQ lookup fails the driver falls back away from `need_irq`.

## Test/Build Signals
Build requires AT91 watchdog definitions, OF/platform, IRQ, PM sleep, and watchdog core. Runtime tests should cover legacy and SAM9X60 variants, reset-vs-software mode, timeout bounds 1..16 seconds, write-delay enforcement, already-running detection, and suspend/resume behavior.
