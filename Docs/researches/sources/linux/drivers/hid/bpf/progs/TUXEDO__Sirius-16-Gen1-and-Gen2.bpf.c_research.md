# Research: sources/linux/drivers/hid/bpf/progs/TUXEDO__Sirius-16-Gen1-and-Gen2.bpf.c

## Purpose

This HID-BPF program suppresses an unwanted F13 key event on TUXEDO Sirius 16 Gen 1 and Gen 2 devices. It edits incoming keyboard reports so the specific usage `0x68` is cleared from both the six-key array region and the later NKRO-style bitmap region.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB VID `0x048d`, PID `0x8910`.
- `ignore_key_fix_event()` is the only hook and runs on device events.
- The expected report length is `37` bytes and expected report ID is `1`.
- Bytes `3..8` are treated as the initial six non-modifier key usage array.
- `data[22]` contains the bitmap bit corresponding to usage `0x68`; the code clears bit `0`.

## Control Flow

- The event hook first ignores reports shorter than `37` bytes.
- It fetches the event data and checks report ID `1`.
- It scans bytes `3` through `8`; any F13 usage value `0x68` is replaced with `0`.
- It clears `data[22] & 0x01`, removing F13 when represented in the additional key bitmap.
- The function returns `0`, meaning report size is unchanged and the event continues after in-place mutation.

## Dependencies

- HID-BPF event helper access through `hid_bpf_get_data()`.
- Stable report format for this laptop keyboard/controller.
- HID usage ID `0x68` representing F13.
- No descriptor fixup or probe function is present, so binding relies on `HID_BPF_CONFIG`.

## Integration Points

- Operates in the HID event path after reports are received but before userspace sees input events.
- Filters only the unwanted key while preserving other keys in the same report.
- Covers both array and bitmap encodings used by the device for parallel key presses.

## Risks

- The absence of a `probe()` size gate makes the event hook depend entirely on VID/PID binding and runtime report-length checks.
- If the keyboard report format changes, clearing `data[22]` could affect a different key.
- Removing F13 may also remove intentional use if future firmware assigns that key for a useful feature.

## Test/Build Signals

- Build signal: compilation should produce a BPF object with only a device-event section and license.
- Runtime signal: pressing the problematic control should no longer emit F13.
- Regression signal: ordinary keys and modifiers in the same reports should continue to pass through.
- Safety signal: reports shorter than `37` bytes or with non-`1` report IDs should be ignored.
