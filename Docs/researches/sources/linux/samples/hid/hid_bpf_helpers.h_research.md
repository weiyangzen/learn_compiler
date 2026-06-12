# Research: sources/linux/samples/hid/hid_bpf_helpers.h

## Purpose

Shared HID-BPF helper declarations for sample eBPF programs.

## Important APIs and Data Structures

Declares HID kfuncs as `__ksym`: `hid_bpf_get_data()`, `hid_bpf_attach_prog()`, `hid_bpf_allocate_context()`, `hid_bpf_release_context()`, and `hid_bpf_hw_request()`.

## Control Flow

The header has no runtime flow; BPF C files include it so the verifier and libbpf skeleton generation know about external HID-BPF kfunc prototypes.

## Dependencies

Depends on `struct hid_bpf_ctx`, HID report enums, BPF CO-RE/vmlinux types, and kfunc exports from the kernel HID subsystem.

## Integration Points

Included by `hid_mouse.bpf.c` and `hid_surface_dial.bpf.c`; also listed as an extra BPF header dependency in the HID sample Makefile.

## Risks

Prototype drift from kernel kfunc definitions will cause build or verifier failures; these helpers are BPF-side declarations, not userspace-callable APIs.

## Test and Build Signals

Build signal is clang/BPF compilation and verifier acceptance of programs using the helpers. Runtime signal is successful HID-BPF data access and hardware requests.
