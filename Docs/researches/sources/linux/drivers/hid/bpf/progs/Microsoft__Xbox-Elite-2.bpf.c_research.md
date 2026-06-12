# Research: sources/linux/drivers/hid/bpf/progs/Microsoft__Xbox-Elite-2.bpf.c

## Purpose

This HID-BPF program fixes the Microsoft Xbox Elite Series 2 controller over Bluetooth so the rear paddles are exposed as normal gamepad buttons. The original descriptor reports the paddles as a single Consumer Control "Assign Selection" usage that Linux maps poorly and SDL ignores.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds Bluetooth Microsoft VID `0x045e`, PID `0x0b22`.
- `OFFSET_ASSIGN_SELECTION` marks descriptor offset `211` where the problematic section begins.
- `ORIGINAL_RDESC_SIZE` gates the expected `464` byte descriptor.
- `rdesc_assign_selection` is the expected original descriptor slice.
- `fixed_rdesc_assign_selection` is the same-size replacement that closes the consumer collection, opens a gamepad collection, and declares buttons `0x15` through `0x18`.
- `_Static_assert` checks replacement slice size and offset bounds at compile time.

## Control Flow

- `hid_fix_rdesc()` fetches descriptor data and compares the slice at offset `211` with the expected original bytes.
- If compatible, it copies the fixed slice over the original in place without changing descriptor length.
- `probe()` accepts only the `464` byte descriptor and also verifies the original slice before allowing attachment.
- No event hook is needed; the controller already sends the paddle bits, and the descriptor change lets the kernel interpret them as buttons.

## Dependencies

- HID-BPF helper APIs and BPF tracing macros.
- Stable Bluetooth descriptor layout for the Elite 2 controller.
- Linux HID gamepad mapping that exposes button usages `21` through `24` as trigger-happy/gamepad inputs.
- SDL or other userspace consumers benefit from the corrected Linux input events but are not directly called.

## Integration Points

- Runs at descriptor fixup time before input devices are created.
- Converts an existing bitfield into standard button usages matching the USB-side kernel behavior.
- Integrates with the Bluetooth HID path only; USB devices are outside this program's binding.

## Risks

- Firmware updates that alter the descriptor slice will cause probe rejection and leave the device unfixed.
- The same-size replacement relies on carefully reusing and ignoring surrounding logical/report-size items; changing the slice without preserving size would corrupt later descriptor offsets.
- If the kernel later fixes this descriptor before HID-BPF runs, the expected slice check will reject attachment.

## Test/Build Signals

- Build signal: static assertions must pass and the BPF program must compile with `-Werror`.
- Probe signal: only a `464` byte descriptor containing the exact Assign Selection slice should attach.
- Runtime signal: four rear paddles should appear as distinct gamepad buttons rather than `KEY_UNKNOWN`.
- Regression signal: non-paddle controller controls should remain unchanged because only the descriptor slice is replaced.
