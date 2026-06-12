# Research: sources/linux/drivers/input/touchscreen/jornada720_ts.c

## Purpose

This file implements the HP Jornada 710/720/728 touchscreen platform driver. It reads samples through Jornada-specific SSP helper functions and reports single-touch absolute coordinates through the input subsystem.

## Important APIs/Data Structures

- `struct jornada_ts` stores the input device, pen-up GPIO, and four raw X/Y sample words.
- `jornada720_ts_collect_data()` reads three low-byte samples and packed high bits for X and Y.
- `jornada720_ts_average()` reconstructs three 10-bit coordinates and returns their average.
- `jornada720_ts_interrupt()` handles pen-up transitions and sample collection.
- `jornada720_ts_probe()` wires the GPIO IRQ and input device.

## Control Flow

Probe allocates state and input device, gets the `penup` GPIO, converts it to an IRQ, sets absolute ranges, requests an IRQ on rising edge, and registers the input device. On interrupt, a high GPIO value reports `BTN_TOUCH` release. Otherwise, the driver starts the Jornada SSP transaction, requests touch samples, averages X and Y sample triplets, reports touch down with coordinates, and ends the SSP transaction.

## Dependencies

The driver depends on platform devices, GPIO descriptors, IRQs, input core, and machine-specific `<mach/jornada720.h>` functions/constants such as `jornada_ssp_start()`, `jornada_ssp_inout()`, `jornada_ssp_byte()`, `GETTOUCHSAMPLES`, and `TXDUMMY`.

## Integration Points

It binds to platform name `jornada_ts`. The board must provide a `penup` GPIO and the Jornada SSP support layer. Userspace sees a host-bus input device named `HP Jornada 7xx Touchscreen`.

## Risks

Sampling is synchronous inside the IRQ handler and relies on machine-specific SSP calls being safe in that context. Only rising-edge IRQs are requested, so pen-down sampling depends on the platform interrupt behavior and GPIO state at handler entry. Coordinate ranges are fixed board calibration values, not parsed from firmware.

## Test/Build Signals

Build requires the Jornada machine header and platform support. Runtime signals include successful GPIO-to-IRQ mapping, input registration, release events when `penup` is high, and coordinate events after a valid `GETTOUCHSAMPLES` reply. Hardware tests should verify averaged coordinates across the fixed 270..3900 X and 180..3700 Y ranges.
