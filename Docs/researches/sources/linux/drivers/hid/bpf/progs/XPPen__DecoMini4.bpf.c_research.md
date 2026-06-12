# Research: sources/linux/drivers/hid/bpf/progs/XPPen__DecoMini4.bpf.c

## Purpose

This HID-BPF program fixes XP-Pen Deco Mini 4 compatibility-mode interfaces. It replaces pad and pen descriptors with corrected tablet descriptors and normalizes pad keyboard shortcut reports into a six-button tablet pad bitmask.

## Important APIs/Data Structures

- `HID_BPF_CONFIG(...)` matches UGEE VID `0x28BD`, PID `0x0929`.
- `RDESC_SIZE_PAD`, `RDESC_SIZE_PEN`, and `PAD_REPORT_ID` select the two compatibility-mode interfaces.
- `LOGICAL_MAX_X`, `LOGICAL_MAX_Y`, `PHYSICAL_MAX_X`, `PHYSICAL_MAX_Y`, and `PRESSURE_MAX` encode values derived from the device's own descriptor query.
- `pad_buttons[]` maps keyboard usage bytes for buttons 1, 2, 4, 5, and 6; button 3 is detected via `BIT(2)` in byte 1.
- `fixed_pad_rdesc[]` declares a keypad/tablet-function-keys descriptor with six button bits and padding.
- `fixed_pen_rdesc[]` declares a corrected pen descriptor with tip, barrel, tablet pick, in-range, X/Y, and 13-bit pressure fields.

## Control Flow

`hid_rdesc_fixup_xppen_deco_mini_4()` reads the descriptor buffer. For a 177-byte pad descriptor, it copies `fixed_pad_rdesc` and returns that size; for a 109-byte pen descriptor, it copies `fixed_pen_rdesc` and returns that size; otherwise it leaves the descriptor unchanged.

`hid_device_event_xppen_deco_mini_4()` reads eight event bytes, ignores non-pad reports, constructs a six-button mask from the modifier byte and keyboard usage bytes, and overwrites the report with `{ PAD_REPORT_ID, button_mask, 0x00, ... }`.

`probe()` accepts only the pad and pen descriptor sizes used in compatibility mode and rejects the raw-mode third interface.

## Dependencies

The program uses `vmlinux.h`, `hid_bpf.h`, `hid_bpf_helpers.h`, and libbpf tracing macros. Unlike the Deco 01/02 files, its descriptors are handwritten byte arrays rather than descriptor-builder macros. It relies on helper constants such as `HID_MAX_DESCRIPTOR_SIZE` and `BIT()`.

## Integration Points

`HID_BPF_OPS(deco_mini_4)` connects the descriptor and event hooks. The descriptor replacement changes the device presentation from keyboard-style shortcut reports to tablet pad and pen input, while the device-event callback ensures live reports match the new pad descriptor.

## Risks

Hard-coded descriptor values assume compatibility mode and specific logical/physical maxima. Raw mode is intentionally ignored. Pad shortcut mappings can drift if firmware or configuration changes them. As with related Deco handlers, button 3 has special modifier-bit detection, and simultaneous shortcut combinations need runtime confirmation.

## Test/Build Signals

Build should confirm the fixed descriptor byte arrays are accepted by the BPF compiler and verifier. Runtime checks should verify pad descriptor size 177 and pen descriptor size 109 are accepted, raw/unknown interfaces are rejected, the pen axes and 13-bit pressure range match expected values, and all six pad buttons map to stable bit positions for single and combined presses.
