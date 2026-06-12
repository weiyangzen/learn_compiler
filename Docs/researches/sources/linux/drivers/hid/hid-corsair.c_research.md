# Research: sources/linux/drivers/hid/hid-corsair.c

## Purpose

`hid-corsair.c` supports several Corsair keyboards and gaming mice. It maps K90 macro/profile keys, controls K90 backlight and record LEDs, exposes K90 macro/profile sysfs attributes, and fixes malformed report descriptors on selected Corsair gaming mice.

## Important APIs/Data Structures

- `struct corsair_drvdata` stores quirk flags and optional K90 macro/backlight state.
- `struct k90_led` wraps an LED class device, cached brightness, work item, and removal flag.
- Module parameter arrays `gkey_codes`, `recordkey_codes`, and `profilekey_codes` let key mappings be configured at module load.
- K90 USB vendor requests include brightness, macro mode, status, get-mode, and profile commands.
- `corsair_mouse_report_fixup()` changes a bad descriptor byte from logical minimum to logical maximum for GLAIVE RGB and Scimitar PRO RGB mouse interface 1 descriptors.

## Control Flow

Probe requires USB, allocates driver data, parses HID reports, and starts HID hardware. On USB interface 0, K90 quirks trigger macro function initialization and backlight LED initialization; failures are warned but do not fail probe. LED brightness changes schedule work that sends USB vendor control messages. K90 sysfs reads and writes query or set macro mode and current profile via USB control transfers. HID event handling updates the record LED cache for macro record start/stop usages. Input mapping remaps G-keys, record keys, and profile keys on the keyboard usage page. Remove tears down macro sysfs/LED state, backlight LED state, and stops hardware.

## Dependencies

The driver depends on HID core, USB control messaging, LED class devices, workqueues, module parameters, and `hid-ids.h`. It uses `to_usb_interface()` and therefore rejects non-USB transports.

## Integration Points

It binds Corsair K90, K70/K70 Rapidfire, GLAIVE RGB, and Scimitar PRO RGB IDs. It integrates with Linux input through special key remapping, with LED class through K90 backlight and record LEDs, with sysfs for K90 macro/profile settings, and with HID descriptor parsing for mouse report fixups.

## Risks

K90 control paths assume interface 0 and fixed USB vendor request formats. LED work uses cached device parent relationships and must be cancelled after marking LEDs removed to avoid control transfers after removal. Sysfs parsing accepts string prefixes for macro mode, so unexpected trailing content may still pass. Descriptor fixup is offset and interface based; firmware changes can miss the fix. Probe continues after K90 feature initialization failures, leaving partial functionality.

## Test/Build Signals

The module builds through `module_hid_driver(corsair_driver)` and exports the HID table. Runtime checks should cover K90 key mappings and configurable module parameters, record LED updates on macro events, backlight brightness get/set, macro mode and profile sysfs reads/writes, descriptor fixup for affected mice on interface 1, and clean LED/work/sysfs teardown on remove.
