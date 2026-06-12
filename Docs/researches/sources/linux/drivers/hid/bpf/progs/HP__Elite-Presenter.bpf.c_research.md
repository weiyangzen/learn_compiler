# Research: sources/linux/drivers/hid/bpf/progs/HP__Elite-Presenter.bpf.c

## Purpose
This HID-BPF program adjusts the HP Elite Presenter Mouse report descriptor so the second mouse-like collection becomes a pointer collection, allowing both mouse and digital laser pointer behavior.

## Important APIs/Data Structures
- `HID_BPF_CONFIG()` matches Bluetooth generic HP VID `0x03F0`, PID `0x464A`.
- `hid_fix_rdesc()` is the descriptor fixup program.
- `HID_BPF_OPS(hp_elite_presenter)` attaches the descriptor fixup.
- `probe()` accepts only the expected 264-byte descriptor.

## Control Flow
The probe program rejects descriptors with unexpected size. During descriptor fixup, the program obtains descriptor memory with `hid_bpf_get_data()` and, if byte 79 is `0x02`, changes it to `0x01`. This turns the second application mouse collection into an application pointer collection.

## Dependencies
It depends on HID-BPF descriptor fixup infrastructure, BPF tracing macros, and descriptor byte offsets for this exact HP Bluetooth device.

## Integration Points
The program attaches as a `hid_rdesc_fixup` operation through HID-BPF struct_ops. The kernel dispatch applies the fix before HID core parses the descriptor during probe/reprobe.

## Risks
The change is a hard-coded byte-level descriptor mutation. The probe checks length but not every surrounding byte, so future descriptor variants of the same size could need stronger validation.

## Test/Build Signals
Signals include BPF load success, probe accepting the 264-byte descriptor, descriptor byte 79 mutation when applicable, and HID core registering separate usable mouse/pointer functions.
