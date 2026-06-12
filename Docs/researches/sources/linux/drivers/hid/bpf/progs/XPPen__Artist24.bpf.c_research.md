# Research: sources/linux/drivers/hid/bpf/progs/XPPen__Artist24.bpf.c

## Purpose

This HID-BPF program targets XP-Pen Artist 24 and Artist 24 Pro USB tablets. It replaces the device's pen report descriptor so the second pen button is exposed as `Secondary Barrel Switch` rather than `Eraser`, then filters known bogus event sequences emitted when firmware tries to emulate eraser behavior on a pen that lacks a rubber-tail eraser.

## Important APIs/Data Structures

- `HID_BPF_CONFIG(...)` declares two supported device IDs: UGEE VID `0x28BD` with PIDs `0x093A` and `0x092D`.
- `fixed_rdesc[]` is the replacement 107-byte descriptor for report ID 7. It preserves X/Y, pressure, tilt, tip, barrel, and in-range fields while remapping the third button usage from Eraser to Secondary Barrel Switch.
- `TIP_SWITCH`, `BARREL_SWITCH`, `ERASER`, and `IN_RANGE` name the state bits in `data[1]` of the pen input report.
- `prev_state` is static BPF state used to compare the current pen-button/proximity state with the previous report.
- `hid_bpf_get_data()` accesses the report descriptor or event payload through `struct hid_bpf_ctx`.
- `HID_IGNORE_EVENT` is returned to suppress bogus reports.

## Control Flow

`hid_fix_rdesc_xppen_artist24()` runs in the report-descriptor fixup hook, gets a 4096-byte descriptor buffer, copies `fixed_rdesc` into it, and returns the new descriptor size.

`xppen_24_fix_eraser()` runs on device events. It reads 10 bytes of event data, extracts `data[1]` as the current state, and exits early when unchanged. If the report goes out of range while the previous report had `TIP_SWITCH` set, it suppresses the report as a false release. Otherwise it records the new state and ignores reports where `TIP_SWITCH` and `ERASER` changed in the same event, which indicates a firmware-generated eraser emulation transition.

`probe()` only accepts interfaces whose descriptor size is 107 bytes, matching the pen interface among the device's exported interfaces.

## Dependencies

The file depends on `vmlinux.h` for kernel/BTF types, `hid_bpf.h` for HID-BPF section names and probe arguments, `hid_bpf_helpers.h` for helper kfunc declarations and constants, and libbpf's `bpf_tracing.h` for `BPF_PROG`.

## Integration Points

`HID_BPF_OPS(xppen_artist_24)` links the fixup and event callbacks into a `.struct_ops.link` object consumed by the HID-BPF loader. The `.hid_bpf_config` metadata allows userspace/kernel tooling to associate the program with the configured USB devices.

## Risks

The event filter is stateful through `prev_state`; if multiple devices shared the same loaded program instance, state isolation would matter. The filter intentionally cannot delay ambiguous out-of-range reports, so it suppresses the known false-release case based on previous tip state. Descriptor offsets and report bit meanings are hard-coded, so firmware descriptor changes can make the fixup or event suppression wrong.

## Test/Build Signals

Build success requires BPF compilation with the HID-BPF helper prototypes and libbpf macros available. Runtime validation should confirm that only the 107-byte pen interface attaches, `probe()` rejects other interfaces, the descriptor exposes Secondary Barrel Switch instead of Eraser for the second button, and pressing/releasing the second button during contact no longer emits false tip-release events.
