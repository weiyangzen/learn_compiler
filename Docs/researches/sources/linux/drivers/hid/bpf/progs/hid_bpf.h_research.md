# Research: sources/linux/drivers/hid/bpf/progs/hid_bpf.h

## Purpose

This small header defines common HID-BPF section names, the struct-ops declaration macro, a helper for setting HID device names, and the probe argument structure used by HID-BPF programs in this directory.

## Important APIs/Data Structures

- `HID_BPF_DEVICE_EVENT` expands to the `struct_ops/hid_device_event` section name used for event callbacks.
- `HID_BPF_RDESC_FIXUP` expands to the `struct_ops/hid_rdesc_fixup` section name used for report descriptor fixups.
- `HID_BPF_OPS(name)` declares a `struct hid_bpf_ops` in `.struct_ops.link`, allowing a BPF object to bind callbacks to HID-BPF operations.
- `hid_set_name(_hdev, _name)` copies a fixed-size string into `_hdev->name`.
- `struct hid_bpf_probe_args` carries HID ID, report descriptor size, up to 4096 descriptor bytes, and a `retval` field for probe accept/reject decisions.

## Control Flow

The header has no runtime control flow. It supplies compile-time macros that source files use to place functions and `struct hid_bpf_ops` instances into loader-recognized ELF sections. Probe functions receive `struct hid_bpf_probe_args`, inspect descriptor metadata, and write `retval`.

## Dependencies

The header assumes `struct hid_bpf_ops` is available from included kernel BTF/vmlinux definitions in source files that include it. It uses `SEC()` as provided by libbpf headers, though it does not include libbpf itself.

## Integration Points

Every listed XPPen source file includes this header to define HID-BPF hook sections and ops registration. The probe argument structure is the contract between HID-BPF probe programs and the loader/kernel side that decides whether to attach the object to a HID device/interface.

## Risks

Section strings and `struct hid_bpf_probe_args` layout are ABI-sensitive for this source tree. A mismatch with the kernel or loader expected layout would cause attach failures or wrong probe behavior. `hid_set_name()` uses `sizeof(_name)`, so it is intended for compile-time arrays/string literals rather than arbitrary pointers.

## Test/Build Signals

Build signals are primarily successful compilation and BTF/ELF inspection showing callbacks in `struct_ops/hid_device_event`, `struct_ops/hid_rdesc_fixup`, and ops objects in `.struct_ops.link`. Probe behavior is validated indirectly by device programs setting `ctx->retval` and attaching only to expected descriptor sizes.
