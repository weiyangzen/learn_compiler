# Research: sources/linux/drivers/hid/bpf/progs/Huion__KeydialK20.bpf.c

## Purpose

This HID-BPF program fixes the USB Huion Keydial K20 remote across default keyboard mode and raw/vendor tablet mode. It replaces or disables descriptors depending on firmware-mode metadata and translates raw vendor or keyboard shortcut reports into a single tablet-pad style report with buttons and wheel state.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Huion PID `0x0069`.
- `UDEV_PROP_HUION_FIRMWARE_ID` and expected prefix `HUION_T21h_` control duplicate default-node suppression.
- Descriptor constants distinguish pad, puck, and vendor descriptors plus keyboard, consumer-control, mouse, puck, and vendor report lengths.
- `fixed_rdesc_vendor` and `fixed_rdesc_pad` define tablet-pad compatible replacement descriptors; `disabled_rdesc_puck` and `disabled_rdesc_pad` suppress inactive nodes.
- `last_button_state` stores the raw mode button bitfield while wheel reports arrive independently.
- Event translation uses a packed `pad_report` containing report ID, dummy stylus bit, dummy X/Y, 32-bit button state, and wheel byte.

## Control Flow

- `k20_fix_rdesc()` disables default pad/puck nodes when the firmware ID prefix matches, fixes the default pad descriptor otherwise, and always fixes the vendor descriptor.
- Raw vendor reports with ID `8` are converted directly: wheel reports set a signed-style wheel byte, and button reports assemble `data[4..6]` into `last_button_state`.
- Default keyboard reports with ID `3` are mapped through a key-usage table plus modifier bits into 18 button bits.
- Wheel events from the default-mode puck are not trusted; default keyboard-mode translation emits wheel `0` and recommends raw tablet mode for reliable wheel operation.
- `probe()` accepts the pad, puck, and vendor descriptor sizes and rejects other interfaces.

## Dependencies

- HID-BPF helper headers and local HID report descriptor helper macros.
- Udev firmware property injection from mode-switching tooling for duplicate-node suppression.
- Stable Huion key mapping between default keyboard shortcuts and physical K20 button positions.
- BPF builtins for descriptor copying and firmware ID comparison.

## Integration Points

- Hooks descriptor and event phases through `HID_BPF_OPS(keydial_k20)`.
- Converts the K20 from a keyboard/consumer/mouse-style device into a tablet pad device usable by graphics applications.
- Works with manual raw-mode switching even if the udev property is absent, because vendor descriptors are always fixed.
- Coordinates with Linux input by exposing physical controls as button usages instead of arbitrary shortcut key sequences.

## Risks

- Firmware descriptor size changes can prevent probe attachment.
- Default-mode wheel support is intentionally absent due to unreliable reports, which may surprise users who do not switch to raw mode.
- Button mapping is hard-coded and assumes one keyboard layout-independent HID usage table.
- The 32-bit button field has more capacity than the current mapping, but descriptor and event report sizes must stay aligned.

## Test/Build Signals

- Build signal: BPF object generation should pass for both large descriptors and local const mapping tables.
- Probe signal: descriptor sizes `135`, `108`, and `18` should be accepted.
- Runtime signal: in raw mode, wheel and button reports should emerge from the vendor report node; in default mode, keyboard shortcuts should appear as pad buttons.
- Regression signal: when firmware ID starts with `HUION_T21h_`, duplicate default pad/puck devices should be hidden.
