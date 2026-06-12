# Research: sources/linux/drivers/input/tablet/kbtab.c

## Purpose
This file implements the USB KB Gear JamStudio tablet driver. It turns 8-byte interrupt reports into pen position, button, pressure, or click-threshold events.

## Important APIs/Data Structures
`struct kbtab` stores the report buffer, DMA address, input device, USB interface, interrupt URB, and physical path. The module parameter `kb_pressure_click` controls whether pressure is reported as ABS pressure or converted into left-button clicks. Driver callbacks are `kbtab_probe`, `kbtab_disconnect`, `kbtab_open`, `kbtab_close`, and `kbtab_irq`.

## Control Flow
Probe validates an interrupt-in endpoint, allocates USB/input resources, sets key and ABS capabilities, configures coordinate and pressure ranges, fills the interrupt URB, and registers input. Opening submits the URB. IRQ handling reports `BTN_TOOL_PEN`, X/Y coordinates, right button, and either pressure or left click depending on `kb_pressure_click`, then syncs and resubmits.

## Dependencies
The driver depends on USB input helpers, coherent DMA allocation, interrupt URBs, unaligned little-endian reads, input core APIs, and module parameter handling.

## Integration Points
It matches USB vendor `0x084e` product `0x1001` and registers as `kbtab`. Input consumers see a tablet-like device with ABS X/Y and optional pressure.

## Risks
The driver always reports pen tool presence and does not model proximity release. If `kb_pressure_click` is not `-1`, pressure is not exposed as an analog axis despite the capability being configured. URB resubmit failure stops input delivery.

## Test/Build Signals
Build follows `CONFIG_TABLET_USB_KBTAB`. Runtime signals include endpoint validation, input registration as `KB Gear Tablet`, pressure threshold behavior from the module parameter, and continuous URB resubmission during tablet activity.
