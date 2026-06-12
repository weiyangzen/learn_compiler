# Research: sources/linux/drivers/hid/bpf/progs/XPPen__Deco01V3.bpf.c

## Purpose

This HID-BPF program fixes XP-Pen Deco 01 V3 pad and pen interfaces. It replaces the pad's keyboard-like shortcut descriptor with a tablet-function-key descriptor and normalizes pad button reports into a bitmask. It also corrects the pen tilt logical range from `[-127, 127]` to `[-60, 60]` when the pen descriptor is encountered.

## Important APIs/Data Structures

- `HID_BPF_CONFIG(...)` matches UGEE VID `0x28BD`, PID `0x0947`.
- `PEN_REPORT_DESCRIPTOR_LENGTH`, `PAD_REPORT_DESCRIPTOR_LENGTH`, `PAD_REPORT_LENGTH`, `PAD_REPORT_ID`, and `PAD_NUM_BUTTONS` define the accepted descriptor/report formats.
- `fixed_rdesc_pad[]` uses HID report descriptor builder macros from `hid_report_helpers.h` to create a tablet keypad application collection for eight function keys.
- `pad_buttons[]` maps keyboard usage bytes to logical pad button indices, with button 3 handled separately through modifier bit `BIT(2)` in `data[1]`.
- `wrong_logical_range[]` and `correct_logical_range[]` identify and patch the pen tilt range at offsets 89 and 101.

## Control Flow

`xppen_deco01v3_rdesc_fixup()` reads the descriptor buffer and switches on `hctx->size`. For the pad descriptor size, it copies `fixed_rdesc_pad` and returns its length. For the pen descriptor size, it conditionally patches two tilt logical range sequences in place, then returns zero to keep the original descriptor length.

`xppen_deco01v3_device_event()` reads eight bytes. If report ID 6 is present, it builds a button bitmask from the modifier byte and bytes 2-7, then replaces the original keyboard report with `{ report_id, button_mask, 0x00, ... }`.

`probe()` accepts only the 102-byte pad descriptor and the 109-byte pen descriptor.

## Dependencies

The file includes `vmlinux.h`, HID-BPF declarations, helper kfuncs, libbpf tracing macros, and `hid_report_helpers.h` descriptor-construction macros. It also relies on the shared `BIT()` macro and `HID_MAX_DESCRIPTOR_SIZE` from helper headers.

## Integration Points

The descriptor fixup changes how the HID input layer and userspace classify the pad, turning shortcut-key reports into tablet pad button reports. The event hook preserves the original report length while remapping key combinations into the bit layout declared by the replacement descriptor. Pen tilt correction integrates with the normal pen input path by editing only the descriptor range bytes.

## Risks

The pad button decoder depends on hard-coded keyboard usages and modifier-bit behavior. If firmware changes shortcut defaults, button mapping will drift. The tilt patch uses fixed offsets in the original 109-byte descriptor and only writes when the old byte sequence matches, so partial descriptor changes may leave the wrong range unmodified. The comments describe button 3 specially; any overlap between modifier bits and shortcut combinations needs careful runtime testing.

## Test/Build Signals

Build should verify the descriptor-builder macros expand into verifier-safe byte arrays. Runtime validation should check `probe()` accepts only sizes 102 and 109, the pad descriptor is replaced with an eight-button tablet function key descriptor, simultaneous pad button presses produce stable bitmasks, and pen tilt reports are exposed with logical min/max `-60` and `60`.
