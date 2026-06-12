# Research: sources/linux/drivers/hid/hid-topre.c

## Purpose
Fixes report descriptors for Topre REALFORCE R2/R3S keyboards whose non-boot interface declares keyboard input as array events while actually sending variable events.

## Important APIs/Data Structures
- `topre_report_fixup()`: detects known descriptor byte patterns and changes the input item flags from `0x00` to `0x02`.
- `topre_id_table[]`: matches REALFORCE R2 108-key, R2 87-key, and R3S 87-key devices.
- `topre_driver`: HID driver with only `.report_fixup`.

## Control Flow
During descriptor parsing, HID core calls `topre_report_fixup()`. The function checks for two known descriptor layouts by size and byte offsets, logs a fixup message, and mutates the descriptor in place so the relevant input item is variable. If neither pattern matches, the descriptor is returned unchanged.

## Dependencies
- HID report fixup callback infrastructure.
- Topre VID/PID constants from `hid-ids.h`.
- Linux module metadata for driver registration.

## Integration Points
- Runs before generic HID input parsing, allowing standard keyboard handling to consume the corrected descriptor.
- Restricts fixups to matched USB device IDs and exact descriptor byte patterns.

## Risks
- Offset-based patching is brittle if firmware changes descriptor layout while keeping the same device ID.
- The guard checks only a short byte sequence; an unexpected descriptor that coincidentally matches could be modified incorrectly.
- No runtime fallback exists beyond returning the original descriptor.

## Test/Build Signals
- Compile checks HID driver registration and Topre ID symbols.
- Runtime validation is successful key reporting on affected non-boot interfaces, with a log line when a descriptor is patched.
