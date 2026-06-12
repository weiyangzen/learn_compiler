# Research: sources/linux/drivers/hid/bpf/progs/Huion__KeydialK20-Bluetooth.bpf.c

## Purpose

This HID-BPF program fixes the Bluetooth Huion Keydial K20 remote. It replaces the pad descriptor, disables the inactive puck node, and translates keyboard, consumer-control, and mouse-style reports into one synthetic tablet-pad report with buttons and wheel movement.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds Bluetooth Huion PID `0x8251`.
- Descriptor constants identify pad and puck descriptor sizes `160` and `114`.
- Report constants identify keyboard report `1`, consumer control report `2`, mouse report `5`, and synthetic report ID `11`.
- `fixed_rdesc_pad` describes a tablet-pad report with button bitfield and wheel; `disabled_rdesc_puck` silences the non-reporting puck interface.
- `last_button_state` preserves button state across consumer-control and mouse wheel reports.
- Local packed `pad_report` overlays the event buffer for synthetic report emission.

## Control Flow

- `k20_bt_fix_rdesc()` replaces the pad descriptor or disables the puck descriptor based on `hctx->size`.
- `k20_bt_fix_events()` gets up to 12 bytes and handles report IDs separately.
- Keyboard reports map HID key usages and modifier bits into 18 button bits, update `last_button_state`, and emit the synthetic pad report.
- Consumer-control reports map Play/Pause to the wheel-center/button bit while preserving other held buttons.
- Mouse reports convert the wheel byte into the synthetic report's wheel field while keeping `last_button_state`.
- `probe()` accepts only the Bluetooth pad and puck descriptor sizes.

## Dependencies

- Uses HID-BPF helpers and report descriptor helper macros from the local HID BPF infrastructure.
- Depends on Bluetooth K20 report byte layout, especially keyboard usages beginning at index `4` and wheel delta at index `6`.
- Uses BPF-compatible arrays and `BIT()`/`ARRAY_SIZE()` style macros.
- No firmware ID or mode-switching udev property is used in this Bluetooth variant.

## Integration Points

- Presents the remote as a Linux tablet pad instead of separate keyboard, consumer, and mouse controls.
- Keeps the wheel button, keyboard-style shortcut buttons, and wheel rotation synchronized through one report ID.
- Registers `keydial_k20_bluetooth` HID-BPF operations for descriptor and event stages.
- Avoids exposing the nonfunctional puck hidraw node by replacing its descriptor with a disabled one.

## Risks

- The report parser assumes known K20 Bluetooth layouts; alternate firmware could shift keyboard or wheel bytes.
- `last_button_state` can leave the wheel-button bit set if the release report is missed.
- Button mapping uses `0xff` placeholders for modifiers, so any real `0xff` usage is deliberately ignored.
- Since all controls are compressed into a synthetic pad report, userspace expecting the original keyboard behavior will see changed semantics.

## Test/Build Signals

- Build signal: BPF compilation should accept the packed bitfield report and report descriptor arrays.
- Probe signal: descriptor sizes `160` and `114` should be accepted and all others rejected.
- Runtime signal: all 18 remote buttons, wheel press, and wheel rotation should appear on the same pad device.
- Regression signal: mouse wheel reports should retain held button state rather than clearing the button bitfield.
