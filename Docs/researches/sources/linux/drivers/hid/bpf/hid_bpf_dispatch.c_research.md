# Research: sources/linux/drivers/hid/bpf/hid_bpf_dispatch.c

## Purpose
This file implements HID-BPF runtime dispatch, HID device lookup/context management, BPF kfuncs for HID I/O, descriptor fixup invocation, and per-device BPF lifecycle helpers.

## Important APIs/Data Structures
- `dispatch_hid_bpf_device_event()`, `dispatch_hid_bpf_raw_requests()`, and `dispatch_hid_bpf_output_report()` run attached `hid_bpf_ops` callbacks.
- `call_hid_bpf_rdesc_fixup()` invokes descriptor fixup programs.
- `hid_bpf_get_data()`, `hid_bpf_allocate_context()`, `hid_bpf_release_context()`, `hid_bpf_hw_request()`, `hid_bpf_hw_output_report()`, `hid_bpf_try_input_report()`, and `hid_bpf_input_report()` are BPF kfuncs.
- `hid_bpf_device_init()`, `hid_bpf_connect_device()`, `hid_bpf_disconnect_device()`, and `hid_bpf_destroy_device()` manage per-HID BPF state.
- `struct hid_bpf_ctx_kern` wraps public BPF context with kernel data and recursion state.

## Control Flow
HID core hooks call dispatch functions with report data. Dispatch builds a context, copies data into allocated buffers when needed, iterates attached ops under RCU/SRCU, and applies returned size changes. Descriptor fixup allocates a max-size buffer, calls the fixup op, and returns either the modified descriptor or original descriptor. Late init registers kfunc sets for struct_ops and syscall BPF programs.

## Dependencies
It depends on HID core operations exposed through `hid_ops`, BTF/kfunc registration, BPF verifier infrastructure, RCU/SRCU, report parsing helpers, and per-device `hdev->bpf` state.

## Integration Points
HID core calls exported dispatch and lifecycle functions. HID-BPF programs consume the exported kfuncs, and struct_ops registration supplies the attached callbacks.

## Risks
Recursion is guarded with `from_bpf`; bypassing it risks deadlock or infinite reentry. Buffer sizes are verifier-sensitive and must remain bounded. Failed kfunc registration logs warnings but returns success, which disables functionality without breaking HID.

## Test/Build Signals
Runtime signals include successful late init kfunc registration, descriptor fixup reprobe, device event mutation, raw request passthrough from BPF, and clean disconnect/destroy without dangling BPF links.
