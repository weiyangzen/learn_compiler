# Research: sources/linux/drivers/hid/bpf/hid_bpf_struct_ops.c

## Purpose
This file registers the `hid_bpf_ops` BPF struct_ops type and enforces verifier/lifetime rules for attaching HID-BPF programs to HID devices.

## Important APIs/Data Structures
- `bpf_hid_bpf_ops` is the `struct bpf_struct_ops` registration object.
- `hid_bpf_verifier_ops` supplies verifier access callbacks.
- `hid_bpf_ops_check_member()` restricts sleepable callbacks to descriptor and hardware I/O hooks.
- `hid_bpf_ops_btf_struct_access()` restricts writable fields to `hid_bpf_ctx.retval` and selected HID string fields.
- `hid_bpf_reg()` attaches ops to a HID device; `hid_bpf_unreg()` detaches them.
- `__hid_bpf_ops_destroy_device()` handles device teardown while BPF links still exist.

## Control Flow
Late init registers the struct_ops type. When userspace loads a `hid_bpf_ops` map/link, init-member code copies `hid_id` and validates flags, then `hid_bpf_reg()` resolves the HID device, checks per-device program limits, installs optional rdesc ops, allocates event data if needed, and links the ops into the device list. Unregister removes the ops and reprobes if descriptor fixup was active.

## Dependencies
It depends on BPF verifier APIs, BTF metadata, HID-BPF public structs, RCU/SRCU synchronization, workqueue/module infrastructure, and helper functions from `hid_bpf_dispatch.c`.

## Integration Points
This is the attachment control plane for dispatch callbacks consumed by `hid_bpf_dispatch.c`. It also causes HID reprobe when descriptor fixup hooks attach or detach.

## Risks
Attach ordering and `BPF_F_BEFORE` affect callback order. Only one rdesc fixup op is allowed per device. Lifetime handling is delicate because BPF links may outlive HID devices.

## Test/Build Signals
Runtime signals include successful `register_bpf_struct_ops()`, accepted/rejected verifier writes as expected, attach limit enforcement, descriptor-fixup reprobe on attach/detach, and safe device destruction with active links.
