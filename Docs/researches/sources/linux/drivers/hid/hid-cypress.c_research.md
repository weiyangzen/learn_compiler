# Research: sources/linux/drivers/hid/hid-cypress.c

## Purpose
This file provides targeted HID quirks for Cypress-based barcode readers, a Cypress two-wheel mouse, and a Varmilo keyboard using Cypress IDs. It fixes malformed report descriptors and remaps a vendor button plus wheel reports so Linux exposes the intended input behavior.

## Important APIs/Data Structures
- Quirk bits include `CP_RDESC_SWAPPED_MIN_MAX`, `CP_2WHEEL_MOUSE_HACK`, `CP_2WHEEL_MOUSE_HACK_ON`, and `VA_INVAL_LOGICAL_BOUNDARY`.
- `cp_rdesc_fixup()` scans a report descriptor for swapped Usage Minimum / Usage Maximum items and swaps the item tags and values.
- `va_logical_boundary_fixup()` recognizes a specific 25-byte Varmilo consumer-control descriptor and corrects an invalid logical minimum from `0x023c` to zero.
- `cp_report_fixup()` selects descriptor fixes according to `hid_get_drvdata(hdev)` quirk bits.
- `cp_input_mapped()` exposes `REL_HWHEEL` when the two-wheel mouse quirk is enabled and suppresses mapping of usage `0x00090005`.
- `cp_event()` tracks usage `0x00090005` as a mode switch and converts vertical wheel events into horizontal wheel events while the mode switch is active.

## Control Flow
`cp_probe()` stores `id->driver_data` quirk bits as HID driver data, parses the HID descriptor, and starts the device normally. During descriptor parsing, `cp_report_fixup()` applies barcode min/max repairs or the Varmilo logical-boundary repair. During input mapping, the two-wheel mouse quirk adds horizontal wheel capability and suppresses the special button usage. During event processing, pressing that special usage sets the runtime `CP_2WHEEL_MOUSE_HACK_ON` bit, and subsequent `REL_WHEEL` events are reported as `REL_HWHEEL` until the usage is released.

## Dependencies
- Linux HID core for report fixup, input mapping, event callbacks, parse/start, and driver data storage.
- Linux input core for `EV_REL`, `REL_WHEEL`, `REL_HWHEEL`, and `input_event()`.
- `hid-ids.h` for Cypress barcode, mouse, and Varmilo device IDs.

## Integration Points
- Registers HID driver `cypress` for several Cypress USB device IDs.
- Descriptor fixups run before normal HID parsing consumes the report descriptor.
- Input-event quirks run after the HID input layer has created mappings and claimed input.
- Runtime quirk state is stored in HID driver data, reusing the same word as the static quirk flags.

## Risks
- `cp_rdesc_fixup()` is broad: it swaps any matching `0x29 ... 0x19` pattern in the descriptor, so unrelated descriptors with the same byte pattern could be changed if assigned the quirk.
- The Varmilo fix depends on exact size and byte offsets; firmware changes may bypass the repair.
- The two-wheel mouse mode bit is stored by rewriting driver data; future code that expects immutable driver data would conflict.
- The horizontal-wheel conversion assumes usage `0x00090005` reliably brackets the alternate wheel mode.
- Suppressing the special usage with `-1` intentionally hides a button from userspace, which is correct only for devices that use it as a wheel-mode modifier.

## Test/Build Signals
- Build should cover HID report-fixup and input-event callback signatures.
- Barcode-reader validation should inspect the post-fix descriptor or confirm that the HID parser sees a valid usage range.
- Varmilo validation should confirm consumer-control keys parse without logical-boundary errors.
- Two-wheel mouse validation should verify normal wheel movement reports `REL_WHEEL`, alternate-mode movement reports `REL_HWHEEL`, and the mode usage is not visible as a regular button.
