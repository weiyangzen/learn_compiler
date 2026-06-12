# Research: sources/linux/drivers/hid/hid-kye.c

## Purpose
This driver fixes Kye/Genius HID devices that ship incomplete or incorrect report descriptors, especially Genius tablets and selected keyboards/mice. It replaces or patches descriptors, supplies correct tablet physical/logical dimensions, adds consumer-control button descriptors, and sends a feature report that enables full tablet mode.

## Important APIs/Data Structures
- Static consumer-control descriptors such as `easypen_m406_control_rdesc[]`, `mousepen_m508x_control_rdesc[]`, and `pensketch_t609a_control_rdesc[]` describe per-model tablet hotkeys.
- `kye_tablet_rdesc[]` and `kye_tablet_mouse_rdesc[]` are template descriptors for tablet pen and optional mouse reports. Their byte offsets are patched by `kye_tablet_fixup()`.
- `kye_tablets_info[]` maps product IDs to X/Y logical maxima, pressure maximums, physical sizes, units, optional mouse support, and optional control descriptors.
- `kye_consumer_control_fixup()` clamps an overbroad Consumer Control Usage Maximum for selected Genius gaming devices.
- `kye_report_fixup()` dispatches per-product descriptor fixes.
- `kye_tablet_enable()` finds feature report ID 5 and writes magic values that switch tablets into absolute-position tablet mode.
- `kye_probe()` parses, starts hardware, applies special open behavior for the Manticore keyboard, and enables tablet mode for known tablets.

## Control Flow
Descriptor handling starts in `kye_report_fixup()`. The Ergo mouse gets in-place byte edits that convert LED-page bits into button usages. Genius Gila, Manticore, and GX Imperator devices get their Consumer Control usage maximum clamped. Tablet products call `kye_tablet_fixup()`, which locates model metadata, copies the common tablet descriptor template into the existing descriptor buffer, patches unaligned little-endian logical/physical values and unit fields, optionally appends a mouse descriptor, optionally appends a model-specific control descriptor, and updates `*rsize`.

Probe then calls `hid_parse()` and `hid_hw_start()`. The Genius Manticore path briefly opens and closes the hardware because the keyboard needs its interfaces opened once. Tablet products call `kye_tablet_enable()`, which searches HID feature reports for report ID 5, validates the field count, fills seven feature values, and sends `HID_REQ_SET_REPORT`.

## Dependencies
- HID core parsing, report fixup, feature report, and hardware APIs from `<linux/hid.h>`.
- Unaligned little-endian helpers from `<linux/unaligned.h>` for patching descriptor byte arrays.
- Device IDs from `hid-ids.h`.
- Generic HID input mapping consumes the corrected digitizer, mouse, button, and consumer-control descriptors.

## Integration Points
- The driver integrates with HID descriptor parsing through `.report_fixup` and with device startup through `.probe`.
- Tablet-mode enabling uses feature report ID 5 from the newly parsed descriptor and sends the command through HID core.
- Corrected descriptors feed downstream Linux input support for absolute pen coordinates, pressure, in-range/touch/stylus buttons, optional relative mouse reports, and tablet hotkeys.
- Device-specific USB IDs select behavior through `kye_devices[]`.

## Risks
- `kye_tablet_fixup()` relies on hard-coded byte offsets into `kye_tablet_rdesc[]` and `kye_tablet_mouse_rdesc[]`; descriptor template changes require offset updates.
- The fixup copies into the original descriptor buffer and only checks total size before appending pieces. Unexpected original descriptor sizes can limit appended control descriptors.
- Unknown tablet product IDs in the tablet switch produce an error and retain the original descriptor, likely leaving the device partially functional.
- The tablet enable sequence uses undocumented magic values; failures return probe errors for tablet devices after hardware has started.
- The Manticore open/close workaround depends on a hardware side effect and may be fragile across transports or firmware variants.

## Test/Build Signals
- Build success requires all referenced Kye/Genius product IDs in `hid-ids.h`.
- Runtime logs identify descriptor fixups and tablet-enable failures.
- Tablet validation should check absolute X/Y ranges, pressure range, physical resolution, stylus buttons, optional mouse reports, and model-specific hotkeys.
- Feature-report tests should verify report ID 5 exists and accepts the enabling sequence.
- Gaming keyboard/mouse tests should confirm consumer keys are not expanded to an excessive usage range.
