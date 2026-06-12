# Research: sources/linux/drivers/hid/bpf/progs/Logitech__SpaceNavigator.bpf.c

## Purpose

This HID-BPF program fixes Logitech/3Dconnexion SpaceNavigator descriptors whose six axes are reported as relative even though the device sends absolute multi-axis controller values. It changes known axis collection `Input` items from relative to absolute.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Logitech VID `0x046d`, PID `0xc626`, any HID group.
- `hid_fix_rdesc()` uses offsets `{32, 36, 49, 53}` to cover known descriptor variants.
- `probe()` accepts descriptor sizes `202`, `217`, and `228`, then rejects devices already fixed at known offset pairs.
- `HID_BPF_OPS(logitech_spacenavigator)` registers a report descriptor fixup only.

## Control Flow

- The descriptor fixup fetches a 4096-byte maximum descriptor window.
- It scans all known offsets and changes `Input (Data,Var,Rel)` encoded as `0x81,0x06` into `Input (Data,Var,Abs)` encoded as `0x81,0x02`.
- `probe()` first gates on known descriptor sizes, then checks whether either known offset pair already contains absolute input declarations.
- No event hook is needed because the raw axis data is already correct; only descriptor semantics are wrong.

## Dependencies

- HID-BPF helper APIs and BPF tracing macros.
- Stable descriptor offsets gathered from known SpaceNavigator variants.
- Linux HID input mapping that treats the corrected fields as absolute axes once the descriptor changes.

## Integration Points

- Runs before HID descriptor parsing so the kernel registers absolute axes for X/Y/Z and Rx/Ry/Rz.
- Complements an older in-kernel quirk whose offsets do not cover all SpaceNavigator units.
- Leaves all report payloads and runtime events untouched.

## Risks

- Unknown firmware variants outside the accepted sizes will not be fixed.
- A same-size descriptor with different offsets could be mispatched, though byte-pattern checks reduce the risk.
- Probe's "already fixed" check only covers known offset pairs and may not detect all future kernel-side fixes.

## Test/Build Signals

- Build signal: successful BPF compilation with the static offsets array.
- Probe signal: descriptor sizes `202`, `217`, or `228` bind only when the axis inputs are not already absolute.
- Runtime signal: input tools should show six absolute axes rather than relative axes.
- Regression signal: descriptor bytes at known axis input offsets should end in `0x02` after fixup.
