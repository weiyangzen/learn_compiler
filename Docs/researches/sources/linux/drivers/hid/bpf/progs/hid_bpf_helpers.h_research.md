# Research: sources/linux/drivers/hid/bpf/progs/hid_bpf_helpers.h

## Purpose

This shared HID-BPF helper header declares kernel helper kfuncs, common constants, cleanup/guard utilities, device ID metadata macros, endian conversion helpers, udev property export helpers, and report-descriptor iteration/bit extraction helpers.

## Important APIs/Data Structures

- HID kfunc declarations include `hid_bpf_get_data()`, context allocation/release, hardware request/output helpers, and input-report injection helpers.
- Workqueue kfunc declarations include `bpf_wq_init()`, `bpf_wq_start()`, and `bpf_wq_set_callback()`.
- `HID_MAX_DESCRIPTOR_SIZE` is 4096 and `HID_IGNORE_EVENT` is `-1`.
- Cleanup utilities include `_cleanup_`, `_release_`, `DEFINE_RELEASE_CLEANUP_FUNC()`, and a `hid_bpf_ctx` release cleanup.
- `DEFINE_GUARD()` and `guard(bpf_spin)` provide scoped spin lock handling for BPF code.
- Bus and HID group constants mirror kernel input/HID identifiers.
- `HID_DEVICE(...)` and `HID_BPF_CONFIG(...)` create `.hid_bpf_config` BTF metadata describing supported devices.
- `hid_bpf_{le,be}{16,32,64}_to_cpu()` and CPU-to-endian macros provide HID-friendly little-endian handling.
- `EXPORT_UDEV_PROP`, `udev_prop_ptr`, and `UDEV_PROP_SPRINTF` support map-backed udev properties.
- `extract_bits()` and iterator macros operate on parsed HID report descriptor structures from `hid_report_descriptor_helpers.h`.

## Control Flow

Most content is macro or inline utility code. `extract_bits()` computes a field's bit range, validates bounds, fast-paths byte-aligned 8/16/32-bit reads, and otherwise assembles bytes with `bpf_for` before masking and shifting. The descriptor iteration macros wrap `bpf_iter_num` to iterate only when array bounds are within fixed maximums.

`HID_BPF_CONFIG(...)` uses preprocessor argument counting to expand up to 15 `HID_DEVICE()` entries into one union placed in `.hid_bpf_config`.

## Dependencies

The header includes `vmlinux.h`, libbpf helper/endian headers, `linux/errno.h`, and `hid_report_descriptor_helpers.h`. It assumes BPF compiler support for cleanup attributes, BPF iterators, kfunc declarations with `__ksym`, weak kfuncs, and BTF-aware map declarations.

## Integration Points

All listed XPPen programs include this header for `hid_bpf_get_data()`, constants, device matching macros, and bit helpers. The async helper header depends on its guard and context helper declarations. Descriptor-parsing users can combine this header with parsed `struct hid_rdesc_descriptor` data to inspect reports and fields safely inside BPF.

## Risks

Macro-heavy device metadata is sensitive to argument-count limits; more than 15 devices require extending the countdown and `_ARG` macros. Cleanup and guard macros rely on compiler cleanup semantics, which can be subtle in verifier-constrained BPF code. `extract_bits()` returns zero both for invalid ranges and legitimate zero values, so callers need external validity checks when ambiguity matters. Weak kfunc declarations may compile but be unavailable on older kernels.

## Test/Build Signals

Build signals include successful BPF compilation, BTF metadata containing `.hid_bpf_config`, and verifier acceptance of cleanup guards and iterator loops. Unit-style runtime checks should cover aligned and unaligned `extract_bits()` cases, endian conversions on target endianness, udev property map formatting, and helper availability for kernels used by the HID-BPF programs.
