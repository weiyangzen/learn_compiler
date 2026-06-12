# Research: sources/linux/drivers/hid/bpf/progs/XPPen__Deco02.bpf.c

## Purpose

This HID-BPF program fixes the XP-Pen Deco 02 pad interface. The device exposes pad controls through a keyboard-like report; this program rewrites the descriptor so the dial and buttons are represented as tablet pad controls and rewrites incoming report ID 3 events into a compact dial/button state.

## Important APIs/Data Structures

- `HID_BPF_CONFIG(...)` targets UGEE VID `0x28BD`, PID `0x0803`.
- `RDESC_SIZE_PAD`, `REPORT_SIZE_PAD`, `REPORT_ID_BUTTONS`, `PAD_BUTTON_COUNT`, and `RDESC_KEYBOARD_OFFSET` describe the original combined descriptor and the report format being fixed.
- `fixed_rdesc_pad[]` is a descriptor macro expansion that preserves the pen descriptor, replaces the keyboard section with a keypad/tablet-function-keys collection, exposes byte 1 as a relative dial, byte 2 as six button bits, and includes vendor padding to keep descriptor size expectations aligned.
- `xppen_deco02_device_event()` maps keyboard usages and dial key codes into `dial_code` and `button_mask`.

## Control Flow

`xppen_deco02_rdesc_fixup()` obtains descriptor memory and, when the descriptor size is 188 bytes, replaces it with `fixed_rdesc_pad` and returns the replacement length.

`xppen_deco02_device_event()` reads the eight-byte report. It ignores all reports except ID 3. For bytes 2-7, it maps `0x2e` to clockwise dial code `1`, `0x2d` to anticlockwise dial code `-1`, and maps the six button key usages to bits 0-5. It then overwrites the report with `{ report_id, dial_code, button_mask, 0x00, ... }`.

`probe()` accepts only the 188-byte pad descriptor.

## Dependencies

The program depends on `vmlinux.h`, HID-BPF section/helper declarations, `hid_report_helpers.h` descriptor macros, and libbpf tracing support. It uses `BIT()` from helper headers and the HID descriptor helper macros for usages, collections, report counts, report sizes, and fixed-size vendor padding.

## Integration Points

The file integrates at HID-BPF report-descriptor and device-event hooks through `HID_BPF_OPS(xppen_deco02)`. The replacement descriptor is intended to make the HID input stack expose an XP-Pen pad with a relative dial and six function keys rather than a keyboard event node.

## Risks

The report decoder intentionally loses key press order because the normalized target is a button mask plus relative dial. Dial values are stored in a `__u8`, so `-1` is encoded as `0xff`; this must match the descriptor's signed 8-bit logical range interpretation. The code has a `BIT(05)` spelling for button 6, which is numerically equivalent to bit 5 in C but should be read carefully. If shortcut mappings are user-configurable or firmware-dependent, hard-coded key usage mappings can become incorrect.

## Test/Build Signals

Build validation should compile the descriptor macro array and BPF event logic. Runtime tests should verify that only descriptor size 188 attaches, report ID 3 is rewritten, clockwise and anticlockwise dial steps produce `1` and `-1`, six buttons map top-to-bottom to bits 0-5, simultaneous button combinations are preserved as a bitmask, and pen input is not lost by the replacement descriptor.
