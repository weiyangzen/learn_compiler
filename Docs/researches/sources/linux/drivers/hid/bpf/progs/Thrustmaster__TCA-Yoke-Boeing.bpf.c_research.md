# Research: sources/linux/drivers/hid/bpf/progs/Thrustmaster__TCA-Yoke-Boeing.bpf.c

## Purpose

This HID-BPF program hides two incorrectly declared vendor-defined inputs on the Thrustmaster TCA Yoke Boeing joystick. Those fields otherwise appear in Linux as a nonphysical `ABS_MISC` axis, so the fix changes their `Input` attributes to constants.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Thrustmaster VID `0x044f`, PID `0x0409`.
- `hid_fix_rdesc_tca_yoke()` expects descriptor length `148`.
- Descriptor offsets `90/91` and `103/104` correspond to the two vendor input items.
- `HID_BPF_OPS(tca_yoke)` registers only the report descriptor fixup.

## Control Flow

- The fixup returns immediately unless the descriptor length is `148`.
- It fetches the descriptor and checks the header indicates Generic Desktop Joystick.
- If offsets `90` and `103` are both `Input` tags (`0x81`), it changes their attribute bytes at `91` and `104` to `0x03`, meaning constant variable absolute.
- `probe()` rejects devices where offset `91` no longer has the original `0x02`, which prevents applying the fix to an already-corrected descriptor.

## Dependencies

- HID-BPF descriptor helper access and BPF tracing macros.
- Stable descriptor offsets for this yoke model.
- Linux HID input mapping behavior where constant inputs are not exposed as physical axes.

## Integration Points

- Runs before Linux creates joystick axes, preventing the bogus vendor fields from becoming input axes.
- Leaves all real yoke axes, hat switch, buttons, and feature reports unchanged.
- Uses descriptor mutation only; runtime report bytes do not need rewriting.

## Risks

- `probe()` does not explicitly check descriptor length, so the offset read assumes HID-BPF probe data is large enough for this bound device.
- Offset-based mutation must be revisited if firmware changes descriptor layout.
- Turning vendor inputs into constants intentionally hides data that might have diagnostic meaning but no physical control.

## Test/Build Signals

- Build signal: BPF object generation with the descriptor fixup should pass.
- Probe signal: already-fixed descriptors with offset `91 != 0x02` should be rejected.
- Runtime signal: Linux should no longer expose a stray `ABS_MISC` axis for this yoke.
- Regression signal: six real axes, hat, and button mappings should remain intact.
