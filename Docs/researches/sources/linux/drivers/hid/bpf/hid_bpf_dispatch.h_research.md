# Research: sources/linux/drivers/hid/bpf/hid_bpf_dispatch.h

## Purpose
This private header declares the kernel-side HID-BPF context wrapper and helper functions shared by dispatch and struct_ops implementation files.

## Important APIs/Data Structures
- `struct hid_bpf_ctx_kern` embeds public `struct hid_bpf_ctx`, a data buffer pointer, and a `from_bpf` recursion flag.
- `hid_get_device()` and `hid_put_device()` manage HID device references by HID ID.
- `hid_bpf_allocate_event_data()` allocates per-device event buffers.
- `__hid_bpf_ops_destroy_device()` clears attached ops state during HID teardown.
- `hid_bpf_reconnect()` triggers HID reprobe for descriptor fixup changes.

## Control Flow
The header itself has no flow. `hid_bpf_struct_ops.c` calls these helpers during BPF link register/unregister and device destruction, while `hid_bpf_dispatch.c` implements them.

## Dependencies
It includes `<linux/hid.h>` and forward-declares `struct bpf_prog`. It assumes public HID-BPF types are available through included HID headers in implementation files.

## Integration Points
This file keeps cross-file HID-BPF internals out of public headers. It connects struct_ops registration logic with the runtime dispatch layer.

## Risks
The helper declarations manage object lifetime. Signature drift or incorrect reference handling can lead to leaked HID device references, stale BPF ops pointers, or failed descriptor reprobes.

## Test/Build Signals
Compile coverage catches mismatched declarations. Runtime validation comes from attach/detach cycles, descriptor fixup registration causing reprobe, and HID device destruction clearing attached operations safely.
