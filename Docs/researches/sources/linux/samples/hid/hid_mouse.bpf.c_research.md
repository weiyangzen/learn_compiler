# Research: sources/linux/samples/hid/hid_mouse.bpf.c

## Purpose

HID-BPF program that modifies a mouse report descriptor and incoming reports to swap/invert axes for a specific demo device.

## Important APIs and Data Structures

Defines struct-ops programs for `hid_device_event` and `hid_rdesc_fixup`, uses `hid_bpf_get_data()`, `bpf_printk()`, and publishes `struct hid_bpf_ops mouse_invert` in `.struct_ops.link`.

## Control Flow

Report-descriptor fixup obtains up to 4096 bytes and swaps Usage X/Y descriptor bytes. Event handling reads a 9-byte input report, logs it, negates Y and X 16-bit fields, writes them back, and returns success.

## Dependencies

Depends on HID-BPF struct_ops, vmlinux BTF types, BPF helper headers, and a report format matching the hard-coded offsets.

## Integration Points

Loaded by `hid_mouse.c` through its generated skeleton; the userspace loader sets `mouse_invert->hid_id` before loading/attaching.

## Risks

Hard-coded descriptor and report offsets are device-specific and can corrupt unrelated HID devices; `hid_bpf_get_data()` can fail permission/size checks; excessive `bpf_printk()` is noisy.

## Test and Build Signals

Build via the HID BPF skeleton pipeline. Runtime signals are successful skeleton load/attach, visible BPF trace prints, descriptor axis swap, and inverted movement on the intended mouse.
