# Research: sources/linux/drivers/hid/hid-glorious.c

## Purpose
`hid-glorious.c` handles descriptor quirks and naming for Glorious mice. It patches known faulty descriptors for Model O/O-/D-style devices and Model I, then starts normal HID input handling.

## Important APIs/data structures
`glorious_report_fixup()` edits report descriptor bytes in place for two known descriptor shapes: a 213-byte consumer-control descriptor with constant flags at three offsets, and a 156-byte Model I keyboard descriptor with an incorrect usage minimum at offset 41. `glorious_update_name()` rewrites `hdev->name` based on product ID. Probe sets `HID_QUIRK_INPUT_PER_APP`.

## Control flow
The HID core calls `.report_fixup` before parsing. Probe sets the input-per-application quirk, parses the possibly patched descriptor, updates the device name, and starts HID with `HID_CONNECT_DEFAULT`. There is no custom runtime event handling.

## Dependencies
The file depends on HID descriptor constants, HID parse/start APIs, and `hid-ids.h` for Sinowealth/Laview vendor and Glorious product IDs.

## Integration points
The `glorious` HID driver matches Glorious Model O, Model D, and Model I IDs. It integrates at descriptor-fixup time and otherwise delegates input operation to standard HID paths.

## Risks
The descriptor patches are size and offset specific; unsupported firmware revisions can remain broken. In-place mutation assumes the HID core-provided descriptor buffer is writable. Naming covers only the listed product IDs, defaulting to "Glorious Device" for future additions.

## Test/build signals
Build is a normal HID driver build. Runtime signals include info logs for descriptor patching and corrected input behavior for consumer controls or Model I keyboard reports. Tests should include known descriptor byte arrays, nonmatching descriptors, and product-name updates for each ID.
