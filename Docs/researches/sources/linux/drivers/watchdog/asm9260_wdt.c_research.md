# Research: sources/linux/drivers/watchdog/asm9260_wdt.c

## Purpose
This driver supports the Alphascale ASM9260 watchdog. It can operate in hardware-reset mode, software-reset mode using the watchdog interrupt path, or debug mode depending on the devicetree `alphascale,mode` property.

## Important APIs/Data Structures
`struct asm9260_wdt_priv` stores device pointers, watchdog device, module and AHB clocks, reset control, MMIO base, IRQ, watchdog frequency, and mode. Important functions include `asm9260_wdt_feed()`, `asm9260_wdt_enable()`, `asm9260_wdt_disable()`, `asm9260_wdt_settimeout()`, `asm9260_wdt_gettimeleft()`, `asm9260_wdt_sys_reset()`, `asm9260_wdt_irq()`, `asm9260_restart()`, `asm9260_wdt_get_dt_clks()`, and `asm9260_wdt_get_dt_mode()`.

## Control Flow
Probe maps MMIO, gets the watchdog reset control, enables and programs clocks to 1 MHz with an internal divide-by-two watchdog frequency, initializes watchdog limits, reads optional timeout and mode from devicetree, optionally requests an IRQ for software/debug modes, sets restart priority, and registers the watchdog. Start enables watchdog and optional reset mode, writes timeout, and feeds the required `0xaa`/`0x55` sequence. Stop resets the watchdog block through reset control. Restart forces a short hardware-reset watchdog sequence and writes an invalid feed pattern.

## Dependencies
The file depends on OF platform probing, clocks, reset controller APIs, MMIO, optional IRQs, delays, and watchdog core APIs.

## Integration Points
It is selected by `ASM9260_WATCHDOG` and built as `asm9260_wdt.o`. Devicetree provides compatible `"alphascale,asm9260-wdt"`, clocks named `"mod"` and `"ahb"`, reset `"wdt_rst"`, optional IRQ, optional `timeout-sec`, and optional `alphascale,mode`.

## Risks
The only stop path resets the watchdog hardware block, so reset-controller availability is mandatory. Software/debug modes depend on optional IRQ delivery. The forced restart path delays for one second and assumes the invalid feed sequence triggers reset. Clock setup failures prevent registration.

## Test/Build Signals
Build signals include reset controller and watchdog core selection. Runtime signals include both clocks enabling, watchdog frequency computed as half the module clock, timeout maximum derived from `BM_WDTC_MAX()`, IRQ request warnings remaining nonfatal, and restart priority 128 registration through the watchdog core.
