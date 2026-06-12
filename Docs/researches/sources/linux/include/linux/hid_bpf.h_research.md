# Research: sources/linux/include/linux/hid_bpf.h

## Purpose
This header defines the HID-BPF context, struct-ops callback contract, internal dispatch hooks, and per-device state used to attach BPF programs to HID devices.

## Important APIs/Data Structures
`struct hid_bpf_ctx` is the user-facing context with HID device pointer, allocated data size, and size/retval union. `struct hid_ops` wraps core HID operations for BPF-aware dispatch. `struct hid_bpf_ops` defines callbacks for device events, report descriptor fixups, raw requests, and output reports. `struct hid_bpf` stores attached programs, descriptor ops, data allocation, mutex, and SRCU state.

## Control Flow
When enabled, HID core dispatches input reports, raw requests, output reports, and descriptor fixups through HID-BPF before or around normal processing. Disabled builds compile dispatch functions to identity/success stubs.

## Dependencies
It includes BPF, mutex, SRCU, and uapi HID headers, and refers to HID report/device types.

## Integration Points
It integrates generic HID core, BPF struct_ops, hidraw request sources, and report descriptor parsing.

## Risks
The user-facing struct layout and callback semantics are ABI-sensitive. Size bounds, recursion prevention via `from_bpf`, SRCU lifetime, and program ordering are key correctness concerns.

## Test/Build Signals
Build with and without `CONFIG_HID_BPF`. Runtime tests should attach programs for descriptor fixup, event filtering, raw request interception, and output report interception, including detach and device removal races.
