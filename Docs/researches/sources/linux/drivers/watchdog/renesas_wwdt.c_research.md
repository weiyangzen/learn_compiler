# Research: sources/linux/drivers/watchdog/renesas_wwdt.c

## Purpose
This driver exposes the Renesas R-Car Window Watchdog Timer. The hardware is expected to be configured by firmware because its setup can only be performed once after boot; Linux adapts to that configuration and starts/kicks the watchdog within the valid window.

## Important APIs/Data Structures
- `struct wwdt_priv` contains MMIO base and embedded `watchdog_device`.
- `WDTA0WDTE` and `WDTA0MD` fields indicate running state, overflow interval, window size, interrupt enable, and error/reset mode.
- `wwdt_start()` writes `WDTA0RUN | WDTA0_KEY` to start/refresh.
- `wwdt_error_irq()` logs timeout events when firmware configured interrupt/error behavior.
- `wwdt_pretimeout_irq()` forwards pretimeout events to watchdog core.

## Control Flow
Probe maps MMIO, obtains the `cnt` clock, computes the configured interval and closed-window size from firmware-programmed registers, initializes watchdog min/max hardware heartbeat values, forces nowayout, requests optional named `error` and `pretimeout` IRQs based on mode bits, and registers the watchdog. Start is the only watchdog operation and writes the run key.

## Dependencies
- Device tree compatibles `renesas,rcar-gen3-wwdt` and `renesas,rcar-gen4-wwdt`.
- MMIO resource and `cnt` clock.
- Optional named IRQs `error` and `pretimeout`, depending on firmware configuration.
- Watchdog core window heartbeat support.

## Integration Points
The driver integrates with watchdog core as an alarm-only/windowed watchdog. It reports hardware running state if firmware already set `WDTA0RUN`, sets `nowayout` unconditionally, and uses watchdog core pretimeout notification when the hardware enables window interrupt events.

## Risks
- Linux cannot safely reconfigure the WWDT; firmware must set sane interval/window/reset behavior before probe.
- Misreported clock rate or bad firmware window settings lead to wrong heartbeat bounds.
- `devm_watchdog_register_device()` return value is ignored in the source, so registration failure would not propagate from probe.
- Nowayout is forced, so userspace cannot stop the watchdog once active.

## Test/Build Signals
Build requires watchdog core, clk, IRQ, OF/platform support, and bitfield helpers. Runtime validation should check firmware-programmed modes, named IRQ availability when mode bits request them, min/max heartbeat calculations, and watchdog core registration visibility.
