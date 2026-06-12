# Research: sources/linux/drivers/hid/bpf/progs/Trust__Philips-SPK6327.bpf.c

## Purpose

This HID-BPF program fixes modifier keys on the Trust Philips SPK6327 keyboard. Its descriptor marks modifier inputs as array fields instead of variable fields, causing modifiers such as Control, Alt, and Super to behave like Left Shift; the fix changes the relevant descriptor byte to variable input.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB VID `0x145f`, PID `0x024b`.
- `hid_fix_rdesc()` mutates descriptor byte `101` from `0x00` to `0x02`.
- `probe()` applies the fix only to interface descriptor size `169`, not the `62` byte interface.
- `HID_BPF_OPS(trust_spk6327)` registers report descriptor fixup only.

## Control Flow

- `probe()` returns success for descriptor size `169` and `-EINVAL` otherwise.
- The descriptor fixup fetches up to 4096 bytes.
- If byte `101` is still `0x00`, it is changed to `0x02`, converting `Input Array` to `Input Variable`.
- There is no event hook because the keyboard reports are usable once the descriptor's input item is corrected.

## Dependencies

- HID-BPF helper APIs and BPF tracing macros.
- Stable descriptor offset for the modifier input item.
- Linux HID keyboard parser semantics for modifier variable fields.

## Integration Points

- Runs at descriptor parsing time for the keyboard interface.
- Restores normal Linux input behavior for modifier keys without userspace changes.
- Leaves the shorter interface and non-modifier report content untouched.

## Risks

- Descriptor offset `101` is hard-coded and only protected by descriptor-size gating.
- If a future descriptor is already fixed, the conditional will not change it, but probe would still attach for size `169`.
- The file name references both Trust and Philips branding; binding is by VID/PID rather than name.

## Test/Build Signals

- Build signal: the minimal BPF descriptor program should compile cleanly.
- Probe signal: descriptor size `169` should attach and size `62` should reject.
- Runtime signal: left/right modifier keys should report distinct correct modifiers instead of all acting as Left Shift.
- Regression signal: ordinary key presses should be unchanged.
