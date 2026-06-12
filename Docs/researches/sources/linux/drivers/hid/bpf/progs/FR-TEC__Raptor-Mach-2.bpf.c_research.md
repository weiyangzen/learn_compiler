# Research: sources/linux/drivers/hid/bpf/progs/FR-TEC__Raptor-Mach-2.bpf.c

## Purpose
This HID-BPF program fixes the FR-TEC/Betop Raptor Mach 2 joystick descriptor and event data so the hat switch is reported in a kernel-friendly range.

## Important APIs/Data Structures
- `HID_BPF_CONFIG()` matches USB generic device VID `0x11C0`, PID `0x5606`.
- `hid_fix_rdesc_raptor_mach_2()` is a `HID_BPF_RDESC_FIXUP` program.
- `raptor_mach_2_fix_hat_switch()` is a `HID_BPF_DEVICE_EVENT` program.
- `HID_BPF_OPS(raptor_mach_2)` attaches both callbacks.
- `probe()` validates the descriptor length and expected unfixed byte.

## Control Flow
The probe program accepts only a 232-byte descriptor whose logical maximum byte at offset 177 is still `0xef`. Descriptor fixup changes that byte to `0x07`. Device-event fixup ignores non-report-ID-1 packets and divides byte 33 by 30 so the hat value maps from the device's 0..239 scale to the expected 0..7 style scale.

## Dependencies
It depends on HID-BPF helper headers, `hid_bpf_get_data()`, BPF tracing macros, and the kernel HID-BPF loader/udev flow that runs the syscall probe before attachment.

## Integration Points
The program attaches through `hid_bpf_ops` and is executed by the kernel HID-BPF dispatch path during descriptor parsing and input event delivery.

## Risks
The fix uses hard-coded descriptor and report offsets. Firmware or descriptor changes can make the probe reject the device or, worse, mutate the wrong byte if validation is weakened.

## Test/Build Signals
Signals include successful BPF compile/load, probe accepting only the expected descriptor, descriptor byte 177 changing to `0x07`, and hat switch events producing values in the intended range.
