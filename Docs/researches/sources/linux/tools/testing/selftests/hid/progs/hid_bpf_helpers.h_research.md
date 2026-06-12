# Research: sources/linux/tools/testing/selftests/hid/progs/hid_bpf_helpers.h

## Purpose

`hid_bpf_helpers.h` provides the BPF-side type and kfunc declarations needed by `progs/hid.c` to compile HID-BPF selftest programs. It deliberately overrides conflicting `vmlinux.h` names so the tests can pin the callback-facing ABI shape they expect.

## Important APIs/Data Structures

- Temporary macro renames hide `vmlinux.h` definitions of HID-BPF structs, enums, and constants before including BTF-generated kernel types.
- `enum hid_report_type` defines input, output, and feature report selectors.
- `struct hid_device`, `struct hid_bpf_ctx`, and `struct hid_bpf_ops` model the fields accessed by the selftest BPF programs with `preserve_access_index` where needed.
- `enum hid_class_request` defines HID class request ids for raw report requests.
- `BPF_F_BEFORE` is locally provided if missing from build headers.
- Weak kfunc declarations cover `hid_bpf_get_data()`, context allocation/release, hardware request/output helpers, input-report injection helpers, and BPF workqueue helpers.

## Control Flow

This header has no runtime control flow. Its compile-time flow first masks names that would otherwise be pulled from `vmlinux.h`, disables automatic kfunc prototypes with `BPF_NO_KFUNC_PROTOTYPES`, includes BTF and BPF helper headers, restores the original names, then declares the local ABI subset used by the program.

## Dependencies

It depends on generated `vmlinux.h`, libbpf helper and tracing headers, `linux/const.h`, and kernel-side BTF/kfunc availability matching the weak symbol names. It also depends on CO-RE preserving field access for the minimal structs used by the tests.

## Integration Points

`progs/hid.c` includes this file as its only HID-BPF ABI source. Userspace never includes it directly, but the generated skeleton reflects programs compiled with these definitions. The `struct hid_bpf_ops` layout is especially important because `hid_bpf.c` writes the first field, `hid_id`, through map initial values before loading the BPF object.

## Risks

Duplicating kernel ABI definitions can drift from kernel headers or BTF. The macro masking approach is intentionally invasive and can fail if new conflicting names are introduced. Weak kfunc declarations help compilation but do not guarantee runtime availability; missing kfuncs or incompatible prototypes appear as load or verifier failures.

## Test/Build Signals

The primary signal is successful BPF compilation and skeleton generation for `progs/hid.c`. Runtime confirmation comes indirectly when all HID-BPF selftests load the object, attach struct ops, call declared kfuncs, and observe expected report transformations.
