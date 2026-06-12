# Research: sources/linux/drivers/hid/hid-evision.c

## Purpose
This driver contains targeted EVision HID quirks. It suppresses bogus consumer-control reports from the EVision ICL01 after keyboard configuration and fixes the TeLink receiver report descriptor so the HID parser sees the intended usage range.

## Important APIs/Data Structures
- `evision_input_mapping()` filters selected consumer-page usages for `USB_DEVICE_ID_EVISION_ICL01`.
- `REP_DSC_SIZE` and `USAGE_MAX_INDEX` define the exact TeLink receiver descriptor shape and byte offset to patch.
- `evision_report_fixup()` changes the TeLink receiver usage maximum from three to five when the descriptor size and marker bytes match.
- `evision_devices[]` lists the EVision ICL01 and EVision TeLink receiver USB IDs.

## Control Flow
During input mapping, `evision_input_mapping()` first limits its behavior to the ICL01 product. It ignores non-consumer-page usages, then returns `-1` for consumer usages interpreted as key-down marker `0x05`, key-up marker `0x06`, configuration-saved event `0x0401`, or reset event `0x0402`. Other usages are left to the generic HID input layer.

During descriptor parsing for the TeLink receiver, `evision_report_fixup()` checks the product ID, exact report descriptor size, expected `Usage Maximum` item tag at `USAGE_MAX_INDEX`, and current value `3`. If all match, it logs the fix and updates the usage maximum to `5`.

## Dependencies
- Linux HID core for input mapping, report fixup, device matching, and module driver registration.
- Linux input constants for consumer-control usage filtering behavior.
- `hid-ids.h` for EVision vendor and product IDs.

## Integration Points
- Registers HID driver `evision` for the EVision ICL01 and EVision TeLink receiver.
- The ICL01 integration is a mapping-time suppression quirk; it does not consume raw events.
- The TeLink receiver integration is a descriptor mutation before normal HID parsing.
- All other behavior is delegated to the generic HID stack.

## Risks
- The ICL01 usage filtering uses bit operations on `usage->hid`; future HID usage encodings must preserve the assumed layout.
- Suppressed consumer usages are unavailable to userspace, so the quirk must stay restricted to the affected product.
- The TeLink descriptor fix is exact-size and exact-offset; firmware changes can skip the fix or require a different patch.
- The source uses a C++-style `//` comment in kernel C code for the usage-max patch note, which compiles but differs from the surrounding comment style.

## Test/Build Signals
- Build validates HID input mapping and report-fixup callback signatures.
- ICL01 runtime validation should confirm bogus configuration/reset/key marker events do not appear while legitimate keyboard input still works.
- TeLink receiver validation should confirm the descriptor byte at `USAGE_MAX_INDEX + 1` is patched to five and that the expected additional usages become available.
- Generic HID behavior should remain unchanged for non-listed EVision products.
