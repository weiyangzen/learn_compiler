# Research: sources/linux/drivers/input/tablet/aiptek.c

## Purpose
This file implements a USB driver for Aiptek HyperPen-family tablets and compatible Genius devices. It supports absolute and relative modes, stylus and mouse tools, macro keys, configurable button mapping, synthetic tilt/wheel values, diagnostics, and sysfs-driven tablet reprogramming.

## Important APIs/Data Structures
`struct aiptek` holds the input device, USB interface, interrupt URB, DMA buffer, feature data, current and pending settings, diagnostics, event counters, jitter state, macro state, and report buffer. `struct aiptek_settings` carries user-tunable modes and mappings. Core callbacks are `aiptek_probe`, `aiptek_disconnect`, `aiptek_open`, `aiptek_close`, and `aiptek_irq`. Control helpers include `aiptek_command`, `aiptek_query`, and `aiptek_program_tablet`.

## Control Flow
Probe allocates resources, initializes default settings, configures input capabilities, finds the interrupt-in endpoint, fills the URB, and tries several programming delays until the tablet reports sane dimensions. Interrupt handling branches on report IDs 1 through 6 to decode relative motion, absolute stylus data, absolute mouse data, and macro-key activity. Sysfs stores update `newSetting`; writing `execute` copies it into `curSetting` and reprograms the tablet.

## Dependencies
The driver depends on USB control transfers, HID report requests, interrupt URBs, input core APIs, sysfs device attribute groups, module parameters, unaligned little-endian access, and timing helpers.

## Integration Points
It matches several Aiptek and KYE USB IDs and registers an input device named `Aiptek`. Sysfs attributes are attached through `aiptek_dev_groups`, providing runtime control over modes, delays, button maps, diagnostics, and tablet metadata.

## Risks
The report parser is large and stateful, with many mode-dependent branches. Sysfs setting updates are staged without explicit locking around IRQ-side reads. Programming depends on device-specific delays and control-transfer responses. Macro key release tracking can leave stale keys if reports are lost.

## Test/Build Signals
Build follows `CONFIG_TABLET_USB_AIPTEK`. Runtime signals include successful programming with a selected delay, nonzero queried ABS ranges, sysfs attributes under the USB device, increasing `event_count`, and meaningful `diagnostic` output when the device sends reports inconsistent with the selected mode.
